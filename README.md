# 电位器调光 · ADC + PWM（BNGU 电控考核 任务一）

> STM32F103C8T6 最小系统板，用 ADC 采集电位器电压，线性映射为 PWM 占空比，控制 LED 亮度。

## 📹 演示视频

**[▶ 点击观看演示（docs/demo.mp4）](docs/demo.mp4)**

> 内容：拧动电位器，LED 亮度从最暗平滑变化到最亮。

---

## 功能

- 旋转电位器，LED 亮度**平滑变化**（0% ~ 100%）
- PWM 频率 **72 kHz**，人眼无可见闪烁
- **1000 级**亮度分辨率（占空比步进 0.1%）
- 一阶低通滤波抑制 ADC 抖动，无跳变

---

## 硬件

| 元件 | 规格 | 数量 |
|---|---|---|
| 主控 | STM32F103C8T6 最小系统板（64KB Flash / 20KB RAM） | 1 |
| 调试器 | ST-Link V2（SWD） | 1 |
| 电位器 | **B10K** 单联旋钮式（15mm 轴） | 1 |
| LED | 红色 / 绿色，3mm 或 5mm | 1 |
| 限流电阻 | **470Ω**，1/4W | 1 |
| 面包板 + 杜邦线 | 400 孔 | 若干 |

> 板子由 ST-Link 的 3.3V 供电（整板电流约 20mA，足够）。

---

## 接线

```
              STM32F103C8T6
             ┌──────────────┐
   3.3V ─────┤ 3.3          │
     [电位器] │              │
             │          PA0 ├──── 电位器中间脚（滑动端）
   GND  ─────┤ G            │
             │          PA1 ├──── 470Ω ── LED阳极 ── LED阴极 ── GND
             │      SWDIO   ├──── ST-Link DIO
             │      SWCLK   ├──── ST-Link CLK
             └──────────────┘
```

| 连接 | 说明 |
|---|---|
| 电位器 两端 | 分别接 3.3V 和 GND（接反会导致亮度方向相反） |
| 电位器 中间脚 | **PA0**（ADC1 的通道 0） |
| **PA1** | TIM2 的通道 2，PWM 输出 |
| LED 长脚 | **阳极**，朝向 PA1 一侧 |
| LED 短脚 | **阴极**，接 GND |
| 470Ω | 串联在 PA1 与 LED 之间，限制电流约 3.2mA |

---

## 实现原理

### 数据流

```
  拧旋钮        分压          采样          平滑          映射         输出
   ┌──┐    ┌──────────┐  ┌─────────┐  ┌─────────┐  ┌──────────┐  ┌────────┐
   │  │───▶│ 0 ~ 3.3V │─▶│ 0 ~ 4095│─▶│ 一阶低通 │─▶│ 0 ~ 1000 │─▶│ 72kHz  │──▶ LED
   └──┘    └──────────┘  └─────────┘  └─────────┘  └──────────┘  └────────┘
            物理世界        数字世界       软件处理      数字世界      硬件输出
```

### 关键配置

| 项目 | 值 | 说明 |
|---|---|---|
| 系统时钟 | 72 MHz | HSE 8MHz × PLL9 |
| APB1 | 36 MHz | 上限 36MHz |
| APB2 | 72 MHz | |
| ADC 时钟 | 12 MHz | APB2 ÷ 6（上限 14MHz） |
| ADC 分辨率 | 12 位 | 0 ~ 4095 |
| ADC 转换模式 | **连续转换** | 转完自动开始下一次 |
| ADC 采样时间 | **71.5 周期**（5.96µs） | 电位器内阻 10kΩ，需要较长充电时间 |
| PWM 定时器 | TIM2 通道 2 | |
| PWM PSC | 0 | 计数频率 72MHz |
| PWM ARR | **999** | 一圈 1000 个计数 |
| PWM 频率 | **72 kHz** | 72MHz ÷ 1000 |
| PWM 模式 | PWM mode 1，极性 High | CNT < CCR 输出高 |
| 控制循环 | 1 kHz（1ms） | `HAL_Delay(1)` |

### 核心公式

```
PWM 频率 = 72MHz / [(PSC+1) × (ARR+1)] = 72,000,000 / (1 × 1000) = 72 kHz
占空比   = CCR / (ARR+1) = CCR / 1000
ADC 电压 = adc / 4095 × 3.3V
映射     = adc × 1000 / 4095
滤波     = 旧值 × 3/4 + 新值 × 1/4
```

> 映射除以 **4095**（而非 4096），使得 ADC 满量程 4095 能映射到 1000，即真正的 100% 占空比。

---

## 代码结构

main.c 中所有用户代码位于 CubeMX 的 `USER CODE` 区内，重新生成代码不会被覆盖。

### 参数定义（PD 区）

PD 区用 `static const` 普通变量保存参数（不使用宏）：

```c
static const uint32_t ADC_FULL_SCALE = 4095u;   /* 12 位 ADC 满量程 */
static const uint32_t PWM_CCR_MAX    = 1000u;   /* 占空比上限 = ARR + 1 */
static const uint32_t FILTER_DIV     = 4u;      /* 一阶低通：新值占 1/4 权重 */
```

> TIM2 的自动重装值 ARR = 999 由 CubeMX 在 `MX_TIM2_Init()` 中直接配置（72MHz / 1000 = 72kHz）。

### 四个功能函数（0 区）

| 函数 | 职责 |
|---|---|
| `Adc_ReadRaw()` | 轮询转换完成（超时 10ms），读 DR 寄存器，返回 0~4095 |
| `Adc_Filter()` | 一阶 IIR 低通，抑制抖动 |
| `Duty_FromAdc()` | 线性映射 0~4095 → 0~1000 |
| `Pwm_SetDuty()` | 钳位后写 TIM2 的 CCR2 寄存器 |

### 启动与主循环（2 / 3 区）

```c
/* 启动：只执行一次 */
HAL_ADCEx_Calibration_Start(&hadc1);        /* ADC 自校准 */
HAL_ADC_Start(&hadc1);                      /* 启动连续转换 */
HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_2);   /* 启动 PWM 输出 */

/* 主循环：采 → 滤 → 算 → 出 */
while (1) {
    uint32_t raw = Adc_ReadRaw();
    uint32_t adc = Adc_Filter(raw);
    Pwm_SetDuty(Duty_FromAdc(adc));
    HAL_Delay(1);
}
```

---

## 调试数据

| 项目 | 实测 / 设计值 |
|---|---|
| 板子 3.3V 引脚 | 3.28 V |
| 面包板电源轨 | 3.27 V |
| 电位器总阻值 | 10.35 kΩ（B10K，误差范围内） |
| PA0 电压范围 | 0.00 V ~ 3.28 V，随旋钮平滑变化 |
| PWM 频率 | 72 kHz |
| 占空比范围 | 0% ~ 100% |

---

## 踩坑记录

| # | 现象 | 原因 | 解决 |
|---|---|---|---|
| 1 | PA0 一直读到 **-0.16V** | 电位器中间脚那根杜邦线没插牢，引脚**悬空** | 重新插紧，先用电表量电压确认 |
| 2 | 时钟树出现**粉色报警**，APB1 = 72MHz | APB1 上限只有 36MHz | APB1 预分频改为 `/2` |
| 3 | ADC 时钟 36MHz，报警 | ADC 上限 14MHz | ADC 预分频改为 `/6`（→12MHz） |
| 4 | 点 "Resolve Clock Issues" 后主频变 16MHz | 自动修复选择"降主频"来消除所有冲突 | 手动把 PLLMul 改回 ×9 |
| 5 | ADC 参数面板找不到 `Resolution` | F103 的 ADC **固定 12 位**，无此选项 | 无需配置 |
| 6 | 三个电位器脚插在同一列，量出来 0Ω | 面包板同一数字下的 5 个孔是连通的 | 改插到 3 个不同数字 |
| 7 | 电位器三个脚插同一列时 LED 无反应 | 三脚短路，分压器失效 | 同上 |

---

## 编译与烧录

### 环境

- STM32CubeMX（配置与代码生成）
- Keil MDK 5 + STM32F1xx 器件包
- ST-Link V2 驱动

### 步骤

1. 用 CubeMX 打开 `exam_L1.ioc`，确认配置后可点 `GENERATE CODE`
   （若 `Drivers/` 中的 CMSIS Lib/DSP 被忽略，CubeMX 会自动补齐所需文件）
2. 用 Keil 打开 `MDK-ARM/exam_L1.uvprojx`
3. `Options for Target`（魔术棒）：
   - `Debug` → `Use: ST-Link Debugger` → `Settings` → `Port: SW`
   - `Flash Download` → 勾选 `Reset and Run`
   - `Target` → 勾选 `Use MicroLIB`
4. `F7` 编译 → `0 Error`
5. `F8` 下载 → 按板子复位键

---

## 目录结构

```
exam_L1/
├── Core/
│   ├── Inc/                  # main.h、HAL 配置头文件
│   └── Src/
│       ├── main.c            # ★ 全部用户代码在这里
│       ├── stm32f1xx_it.c    # 中断服务函数
│       ├── stm32f1xx_hal_msp.c
│       └── system_stm32f1xx.c
├── Drivers/
│   ├── CMSIS/                # 内核与器件头文件
│   └── STM32F1xx_HAL_Driver/ # HAL 库
├── MDK-ARM/
│   ├── exam_L1.uvprojx       # Keil 工程
│   └── startup_stm32f103xb.s # 启动文件
├── exam_L1.ioc               # ★ CubeMX 配置文件
├── .gitignore
└── README.md
```

> `Drivers/CMSIS/Lib`（34MB 预编译库）与 `Drivers/CMSIS/DSP`（12MB）本项目未使用，已在 `.gitignore` 中排除，可由 CubeMX 重新生成。
