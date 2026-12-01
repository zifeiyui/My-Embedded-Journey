# Variables & Data Types

## Core Concepts
- char = 小碗（1字节） %c 存字母&开关 
- int = 中碗（4字节） %d 存没小数点的整数 
- float = 精密碗（4字节） %f & %.1f 存有小数点数据


## Bugs & Errors
- **Bug 1: char overflow(溢出)**
  - *Symptom* 改变char = 300; 打印出44
  - *Root Cause* char只有1字节(8bit) 数据最大范围 < (1<<8) -1  = 255
    8位数据装不下300 发生数据截断 300 - 256 = 44
  
- **Bug 2: 单引号引发的降级错误（字符 vs 数字）**
  - *Symptom* 代码写为 char my_level = '300'; 打印结果为0
  - *Root Cause* 在C语言中 单引号''代表字符 '300' 属于多字符常量 1字节的char装不下3个字符 编译器处理时 直接丢弃前面两个 '3' 和 '0'  只取了最后一个字符 '0' 所以打印出 0
    想要存纯数字 就不用单引号 只写数字即可

- **Bug 3: %c掩盖溢出截断**
  - *Symptom* 给char = 300; 用%c(按字符打印) 屏幕上结果没显示 只有一个 ，
  - *Root Cause* 数据截断 char只有8位 300的二进制是1 0010 1100 砍掉最高位是0010 1100 十进制是44
     ASCII映射 使用%c 计算机会把44当成ASCII码去查表 44对应的字符是 , 所以显示是 ,


      
## Deep dive
- 计算机底层全是 0 和 1 char就是8个格子
- 
