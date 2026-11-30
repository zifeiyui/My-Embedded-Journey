# Variables & Data Types

## Core Concepts
- char = 小碗（1字节） %c 存字母&开关 
- int = 中碗（4字节） %d 存没小数点的整数 
- float = 精密碗（4字节） %f & %.1f 存有小数点数据


## Bugs & Errors
- **Bug 1: char overflow(溢出)**
  -*Symptom* 改变char = 300; 打印出44
  -*Root Cause* char只有1字节(8bit) 数据最大范围 < (1<<8) -1  = 255
  8位数据装不下300 发生数据截断
  
- **Bug 2: 单引号引发的降级错误（字符 vs 数字）**
  - *Symptom* 代码写为 char my_level = '300'; 打印结果为0
  - *Root Cause* 在C语言中 单引号''代表字符 '300' 属于多字符常量 1字节的char装不下3个字符 编译器处理时 直接丢弃前面两个 '3' 和 '0'  只取了最后一个字符 '0' 所以打印出 0
    想要存纯数字 就不用单引号 只写数字即可


      
## Deep dive
