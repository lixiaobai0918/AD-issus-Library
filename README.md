# Celestial 电子元件库 · 中文导航

**先按用途找文件。** 画原理图从 symbols 开始，画板再找 footprints。只需要几种器件时，点进下表索引，打开目标文件后用 Download raw file 单独下载。

| 原目录 | 中文分类 | 用在哪里 | 大小 |
|---|---|---|---:|
| [symbols](./symbols) | [原理图符号索引](./symbols-CN.md) | 按电路功能或芯片系列找 SchLib，查看引脚号和引脚名称。 | 67.0 MiB |
| [footprints](./footprints) | [PCB 封装索引](./footprints-CN.md) | 按封装外形、连接器厂商或元件类型找 PcbLib，查看焊盘、孔径和边界。 | 647.5 MiB |
| [STEP](./STEP) | [三维模型索引](./STEP-CN.md) | 用于装配、高度和干涉检查。只画原理图时可以跳过。 | 1693.5 MiB |
| [images](./images) | [预览图片索引](./images-CN.md) | 用于浏览符号和焊盘外观。图片不能作为 AD 元件库安装，覆盖范围也有限。 | 39.3 MiB |
| [BOM](./BOM) | [BOM-DB Library Template.xlsx](./BOM/BOM-DB%20Library%20Template.xlsx) | 输出物料清单时参考的 Excel 模板。 | 14 KiB |
| [Templates](./Templates) | [Footprint Defaults.PCBLIB](./Templates/Footprint%20Defaults.PCBLIB) | 制作自定义封装时参考默认设置。 | 106 KiB |

文件大小按当前 Git 树中的未压缩文件计算，统计不含本次添加的说明。文件数与器件型号数不同。 **节省空间**时可先跳过 STEP 和 images。仅 [Resistor TH Axial](./STEP/Resistor%20TH%20Axial) 一项就约占 621.5 MiB，主要是不同规格的轴向直插电阻模型。

### 按电路找库

| 设计任务 | 符号从哪里找 | PCB 侧怎么选 |
|---|---|---|
| STM32F103C8T6 最小系统 | [SCH - MCU - STM32 - ST MICROELECTRONICS STM32F103C(8-B)TX LQFP48.SchLib](./symbols/MCU%20-%20STM32/SCH%20-%20MCU%20-%20STM32%20-%20ST%20MICROELECTRONICS%20STM32F103C%288-B%29TX%20LQFP48.SchLib)，也有 [ARM Cortex](./symbols/ARM%20Cortex) 下的通用 48 脚符号 | 同时查 [Leaded - LQFP](./footprints/Leaded%20-%20LQFP) 和 [Leadless - LQFP](./footprints/Leadless%20-%20LQFP)。后者沿用原目录名。按封装图核对脚距、本体和 1 脚位置。 |
| 降压电源 | [Power - Switchmode](./symbols/Power%20-%20Switchmode)、[Passives](./symbols/Passives) | [Power Inductors](./footprints/Power%20Inductors) 放功率电感，[Capacitor - MLCC](./footprints/Capacitor%20-%20MLCC) 放陶瓷电容。 |
| 采样与信号调理 | [ADC](./symbols/ADC)、[Opamp](./symbols/Opamp)、[Power - Voltage References](./symbols/Power%20-%20Voltage%20References) | 按料号后缀确认封装，再查 [Leaded - SOIC](./footprints/Leaded%20-%20SOIC)、[Leadless - QFN](./footprints/Leadless%20-%20QFN) 等。 |
| USB 接口 | [Interface - USB](./symbols/Interface%20-%20USB) 找接口芯片，[Connectors](./symbols/Connectors) 找连接器符号 | [Connector - USB](./footprints/Connector%20-%20USB) 按插座料号核对固定脚、板边和开槽。 |

### 本地使用与数据库使用

- **只取几个元件**　在 AD 的 Components 面板打开 File-based Libraries Preferences，选择 Install，添加下载的库文件。不同版本的菜单位置可能不同。放置符号后检查 Models 中关联的 Footprint，核对引脚号与焊盘号、1 脚方向和实际尺寸。 部分符号依靠数据库匹配封装，单独打开时可能需要手动关联。
- **按订货型号查参数**　按[上游配置说明](https://altiumlibrary.com/GetStarted/ConfigureAltium)设置数据库连接，再使用 [Altium Database Library V2.DbLib](./Altium%20Database%20Library%20V2.DbLib)。GitHub 副本只包含库文件与配置，完整的器件参数和配对关系依赖上游云数据库。
- **维护库工程**　[Altium Library.DsnWrk](./Altium%20Library.DsnWrk) 是工作区，[Altium Database Library V2.LibPkg](./Altium%20Database%20Library%20V2.LibPkg) 和 [Celestial Library.LibPkg](./Celestial%20Library.LibPkg) 是库工程。只放置器件时可以跳过这三个文件。

**其他 AD 库**　[ChilaBoard · 按型号查库](https://github.com/lixiaobai0918/AD-chilaboard-Library) · [国内合集 · STM32 与 ESP](https://github.com/lixiaobai0918/AD-Hyf338-Library) · [社区库 · Net Tie 与独立库](https://github.com/lixiaobai0918/AD-Altium-Designer-addons-Library)

---

## 上游原始说明


![Library Component Count](https://img.shields.io/endpoint?style=for-the-badge&url=https%3A%2F%2Fportal.altiumlibrary.com%2Fapi%2Fdata%2FComponentCount%2FComponents) ![Built for Altium](https://img.shields.io/badge/platform-altium-yellow?style=for-the-badge) [![Website](https://img.shields.io/website?down_color=lightgrey&down_message=offline&label=website&style=for-the-badge&up_color=green&up_message=online&url=https%3A%2F%2Faltiumlibrary.com)](https://altiumlibrary.com) [![Portal](https://img.shields.io/website?down_color=lightgrey&down_message=offline&label=portal&style=for-the-badge&up_color=green&up_message=online&url=https%3A%2F%2Fportal.altiumlibrary.com)](https://portal.altiumlibrary.com)

# Celestial Altium Library
The Celestial Altium Library is a massive, free, open source database library for Altium Designer created by [Altium Industry Expert Mark Harris](https://resources.altium.com/authors/mark-harris). The database is hosted on a dedicated cloud platform built for the library, to ensure you always have the latest components.

The Celestial Altium Library was designed from conception to contain high-quality data, with accurate footprints and exceptional 3D models. It is free to use, and open source. The Celestial Altium Library contains a vast array of components already, and is under active development to expand component coverage.

Build your next project faster, create beautiful schematics and stunning 3D PCBs with the Celestial Altium Library.

Love electronics? Need help with the library? Join us on Discord!

[![Discord](https://img.shields.io/discord/561626546083856405?logo=discord&style=for-the-badge)](https://discord.gg/MEQ5Xe5)

# Database Access
You can register for free access on the [Altium Library Portal](http://portal.altiumlibrary.com/Identity/Account/Login). 

For full instructions, see the [Celestial Library Website](https://altiumlibrary.com/GetStarted).


# Why use an Altium DBLib over an Integrated Library?


The Celestial Altium Library database is cloud-hosted; as new components are added to the library, they are immediately available in Altium. The library's schematic symbols and PCB footprints are hosted in GitHub allowing you to quickly clone the latest library files to your computer if they are needed for the new components.  
  
A database library creates the linkage between a schematic symbol and PCB footprint on your computer, and also provides all of the technical parameters and pricing data for a component. This connection allows the library to contain every real-world capacitor, resistor, and other component types, with relatively few files on your computer.  

Altium Database libraries make you design your schematic with the part you are going to use, rather than a generic schematic symbol/footprint combination. Rather than selecting "RJ45 Jack," you instead choose Amphenol Commercial Products part number RJCSE538001. This component selection is reflected in your Bill of Materials - the entire BOM fills itself out, meaning no more trying to remember exactly what part you intended to put in there was, or what voltage that capacitor was. Even if you are using an ActiveBOM in your project, the library will save you time as you do not need to set component properties after placing each component.  
  
Without the Celestial Altium Library, you might find yourself looking for passive components on supplier websites to find a low-cost option, and then searching for those parts in the Manufacturer Part Search panel in Altium. Once you find the part you want, you can assign the properties to the schematic symbol in your project. With the library, however, you can rapidly sort through thousands of components to narrow down the list of relevant parts and then place the cheapest in-stock option directly into your design - all with Altium. Components added with the library will generate an excellent bill of materials for your project with or without ActiveBOM.  
  
Save time on the design, and significantly reduce errors by placing real-world parts directly from the library.

# Why use the  Library?

## Data

All components in the database contain all relevant technical parameters, allowing you to search/filter within Altium for the part you require. If your design calls for a 1.0uF, 25V 0603 ceramic capacitor, open the 0603 ceramic capacitors list, group by value, then by voltage, and sort by price to find the cheapest option available.

![enter image description here](https://altiumlibrary.com/media/8de9f75f-1d8c-437a-89cf-350c035d0fc8/W83Rmw/Features/wnShbBZP42.gif)

Each component in the database contains a link to supplier pages and a link to the datasheet allowing rapid access to reference materials. As all technical parameters and pricing data is available, your BOM can be populated automatically with all relevant information for purchasing.

### Footprints
Every component has a footprint that matches the manufacturer's recommended footprint, or if a recommendation is not available, an IPC Compliant footprint for the specific package sizing. Only highly standardized passive components utilize generic footprints; all other parts have manufacturer-specific land patterns.

Each footprint features a high quality, dimensionally accurate, correctly colored 3D model. Every 3D model in the library is created from scratch to the manufacturer's drawings. This attention to detail ensures excellent 3D collision checking and eases MCAD integration when designing enclosures and associated parts.  
  
Every part's center position is where a pick and place machine's head should collect the component. For companies running an in house Pick and Place machine, this is very convenient and allows faster machine setup. Your pick and place export list for products built with the Celestial Altium Library contains centers in the correct location.

### Symbols 
Library symbols are standardized as much as possible. This standardization ensures you will find pins where you expect them to be, such as VCC in the top left, GND in the bottom left, user function pins on the right (controllable inputs/outputs). Standard protocols like SPI have the pins in the same order in every part where other library standards don't have a higher priority. All components within a database category have similar pin layouts/groupings where possible. This preciseness makes it extremely easy to read and follow schematics created with the library.  
  
All passive components, such as resistors and capacitors, all have the same size symbol lead span, keeping your schematics tidy.

# Sponsors
[![Cofactr sponsors Altium Library](https://github.com/issus/altium-library/blob/master/images/Cofactr_logo_clover_300px.png?raw=true)](https://www.cofactr.com/)

$100/mo Sponsor: [Cofactr’s](https://www.cofactr.com/) **procurement** tools, **inventory** management, and automated **kitting** get you to manufacturing faster and easier than ever.

# Contributing
Want to contribute? Great!
Join us on Discord and let the community know what you can do, we'll find something for you!

## License
The library does not follow a specific open-source license. The Celestial Altium license is simple:

-   You may use this library commercially in contract work, products for sale, or any other commercial project not related to selling footprints/symbols/3D models.
-   You may not charge anyone for the footprints, 3D models, or schematic symbols contained in this library.
-   You should give your clients a copy of this library, and you must attribute the source back to this website.
-   You may not claim credit for the work in this library unless you have contributed it yourself.

----

[//]: # (These are reference links)


