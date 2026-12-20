# Лекция 3. Дешифратор.

### Вступление

Вся цифровая схемотехника построена на рассмотрении задачи на различных уровнях абстракции, и в данной лекции мы перейдем от логических элементов (базиса цифровой схемотехники, ниже которого только физика) к комбинационным блокам более высокого уровня абстракции, одним из которых как раз и является дешифратор.

Концептуально, дешифратор играет роль "распределятора", который с помощью малого числа управляющих входов (например, 3) выдает единицу на единственный выбранный выход из большого их числа (для 3 входов пусть будет 8 выходов).Применяется данный блок в микросхемах памяти, управлении различной периферией (например, драйвер семисегментного индикатора) и при построении **мультиплексора** (аппаратного представления if/else, про который будет следующая лекция).

Сам по себе дешифратор как блок не является необходимым к изложению по мнению автора, но читатель может узнать новые применения конструкций на языке System Verilog и "плавно" перейти от элементарных функциональных ячеек к более высокому уровню абстракции (именно поэтому и существует эта лекция).

### Различные дешифраторы и их реализация.

Самым простым (и используемым чаще всего) является "двоичная кодировка" номера выхода дешифратора, на который будет подана 1. Для "осознания" данного принципа построим простейший из дешифраторов - **DX-1**.

**Пример 1. DX-1.**

<img src="media/DX-1.svg" style="width: 30%; height: auto;" />

Из принципа, рассмотренного выше, таблица истинности DX-1 выглядит, как:

| sel | out_0 | out_1 |
| :---: | :---: | :---: |
| 0 | 1 | 0 |
| 1 | 0 | 1 |

<div class="page"/>

То есть, мы буквально реализовали условие, что если **select = 0**, то **1** будет подана на **out_0**, если **select = 1**, то **1** будет подана на **out_1**.

Для комбинационных схем временная диаграмма и таблица истинности эквивалентны, но для более явного пояснения метода 
построения DX-1 на элементарной логике авторы привели и временную диаграмму:

<img src="media/dx_1_wavedrom.png" style="width: 100%; height: auto;" />

В данной временной диаграмме/таблице истинности out_0 соответствует **~sel**, а out_1 соответствует **sel** (что можно получить как и из правила построения функций, так и просто при внимательном взгляде на таблицу истинности DX-1).

 Таким образом, мы получили схему DX-1, представленную ниже:


<img src="media/DX-1_INSIDE.svg" style="width: 40%; height: auto;" />

Ниже представлено описание на System Verilog данного дешифратора:

```systemverilog
module decoder1(
	input   sel,
	output  out_0, out_1
);
assign out_0 = ~sel;
assign out_1 =  sel;
endmodule 
```

<div class="page"/>

**Пример 2. DX-2**

На данном примере мы более конкретно разберем принцип, по которому выбирается выход дешифратора, на который подается 1.

<img src="media/DX-2.svg" style="width: 40%; height: auto;" />

 Мы представим, что управляющие входы (управляющая шина) дают нам некое число в двоичной системе, на выходной пин с данным номером подается **1**

В данном представлении **sel[0]** = **sel_0** и **sel[1]** = **sel_1**

<img src="media/dx_2_wavedrom_1.png" style="width: 100%; height: auto;" />

Или же **sel_n** - это коэффициент перед $2^{n}$, суммируя все $sel_{n} \cdot 2^{n}$  получаем номер пина, на который подается **1**

Таким образом, мы получили таблицу истинности DX-2

| sel_1 | sel_0 | out_0 | out_1 | out_2 | out_3 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

<div class="page"/>

В виде временной диаграммы работа данного дешифратора представлена ниже:

<img src="media/dx_2_wavedrom_0.png" style="width: 100%; height: auto;" />

Схема, построенная по таблице истинности представлена ниже:

<img src="media/DX-2_INSIDE.svg" style="width: 50%; height: auto;" />


На System Verilog данный дешфиратор можно написать, например, через комбинационную логику "напрямую":

```systemverilog
module dx_2_from_logic (
	input  [1:0] sel,
	output [3:0] out
);

assign out[0] = ~sel[0] & ~sel[1];
assign out[1] =  sel[0] & ~sel[1];
assign out[2] = ~sel[0] &  sel[1];
assign out[3] =  sel[0] &  sel[1];

endmodule
```

<div class="page"/>
Разумеется, при описании дешифратора никто не использует его описанием через элементарные логические элементы, используется обычно конструкция **case** внутри **always_comb**, которая по описанию может синтезировать дешифратор:

```systemverilog
module dx_2_from_case (
	input        [1:0] sel,
	output logic [3:0] out
);

always_comb begin
	case(sel)
		2'd0 : out = 4'b0001;
		2'd1 : out = 4'b0010;
		2'd2 : out = 4'b0100;
		2'd3 : out = 4'b1000;
	endcase
end

endmodule
```


**Тестирование DX-2 в среде моделирования Modelsim**

Ниже представлен результат тестирования описанного блока в modelsim:


<img src="media/dx_2_from_logic_tb_wave.png" style="width: 100%; height: auto;" />

<div class="page"/>

Ниже представлен общий план тестирования в modelsim:

<img src="media/dx_2_from_logic_tb.png" style="width: 100%; height: auto;" />

В симуляции можно увидеть следующее:
1. Каждые 10нс подаются на вход значения двух бит. На представленной фотографии они представлены в графе sel
2. В графе out представлены соответствующие выходные значения для каждых двухбитных чисел.
3. Для наглядности так же можно посмотреть на результат в VSIM.

Тестовый стенд (testbench) для дешифратора представлен ниже:
  
```systemverilog
`timescale 1ns/1ps  // Единицы и точность времени для симуляции
module tb_dx_2_from_logic; 

  // Порты для связи с тестируемым модулем (DUT — Device Under Test)
  logic [1:0] sel;   // вход sel
  logic [3:0] out;   // выход out

  // Подключаем тестируемый модуль
  dx_2_from_logic dut (
    .sel(sel),
    .out(out)
  );

  initial begin
    // Включаем запись сигналов в файл VCD (для просмотра в GTKWave)
    $dumpfile("dx2_tb.vcd");
    $dumpvars(0, tb_dx_2_from_logic);

    // Заголовок в консоли
    $display(" time | sel | out");
    $display("------+-----+------");

    // Перебираем все значения sel от 0 до 3
    sel = 2'b00; #10;  // ждем 10 нс, чтобы увидеть результат
    $display("%4t | %b | %b", $time, sel, out);

    sel = 2'b01; #10;
    $display("%4t | %b | %b", $time, sel, out);

    sel = 2'b10; #10;
    $display("%4t | %b | %b", $time, sel, out);

    sel = 2'b11; #10;
    $display("%4t | %b | %b", $time, sel, out);

    // Завершаем симуляцию
    $finish;
  end

endmodule
```


**Пример 3. Найти выход, на который будет подана 1**


<img src="media/DX-2_TASK.svg" style="width: 50%; height: auto;" />


m = $0 \cdot 2^{0} + 1 \cdot 2^{1}$ = 2 - на второй выход будет подана **1**


<img src="media/DX-2_TASK_SOLVE.svg" style="width: 50%; height: auto;" />

<div class="page"/>

**Пример 4. Дешифратор DX3.**


<img src="media/DX-3.svg" style="width: 30%; height: auto;" />

Рассмотрим в качестве примера также дешифратор DX-3, который построен по такому же принципу "детекторов 1":


<img src="media/DX-3_TASK_SOLVE.svg" style="width: 30%; height: auto;" />

<div class="page"/>

На System Verilog DX-3 можно также описать  "прямого описания" через **assign**:

```systemverilog
module my_DX_3_logic (
	input  sel_0,
	input  sel_1,
	input  sel_2,
	
	output out_0,
	output out_1,
	output out_2,
	output out_3,
	output out_4,
	output out_5,
	output out_6,
	output out_7
);

assign out_0 = ~sel_0 & ~sel_1 & ~sel_2;
assign out_1 =  sel_0 & ~sel_1 & ~sel_2;
assign out_2 = ~sel_0 &  sel_1 & ~sel_2;
assign out_3 =  sel_0 &  sel_1 & ~sel_2;
assign out_4 = ~sel_0 & ~sel_1 &  sel_2;
assign out_5 =  sel_0 & ~sel_1 &  sel_2;
assign out_6 = ~sel_0 &  sel_1 &  sel_2;
assign out_7 =  sel_0 &  sel_1 &  sel_2;

endmodule
```

**Проверка DX-3 в среде моделирования Modelsim**

Ниже представлен результат тестирования описанного блока в modelsim:

<img src="media/tb_my_DX_3_logic_wave.png" style="width: 100%; height: auto;" />

<div class="page"/>

В симуляции можно увидеть следующее:
1. Каждые 10нс подаются на вход значения трех бит. На представленной фотографии они представлены в графе sel
2. В графе out представлены соответствующие выходные значения для каждых трехбитных чисел.
3. Для наглядности так же можно посмотреть на результат в VSIM.


Ниже представлен testbench, который проверяет данный DX-3:
  
```systemverilog
`timescale 1ns/1ps

module tb_my_DX_3_logic;

  // Сигналы для входов
  logic sel_0;
  logic sel_1;
  logic sel_2;

  // Сигналы для выходов
  logic out_0;
  logic out_1;
  logic out_2;
  logic out_3;
  logic out_4;
  logic out_5;
  logic out_6;
  logic out_7;

  // Подключаем тестируемый модуль (DUT)
  my_DX_3_logic dut (
    .sel_0(sel_0),
    .sel_1(sel_1),
    .sel_2(sel_2),
    .out_0(out_0),
    .out_1(out_1),
    .out_2(out_2),
    .out_3(out_3),
    .out_4(out_4),
    .out_5(out_5),
    .out_6(out_6),
    .out_7(out_7)
  );

  initial begin
    // Записываем VCD-файл для просмотра сигналов в GTKWave
    $dumpfile("dx3_tb.vcd");
    $dumpvars(0, tb_my_DX_3_logic);

    // Заголовок
    $display("time | sel_2 sel_1 sel_0 | out_7..out_0");
    $display("-----+--------------------+--------------");

    // Перебираем все входные комбинации от 000 до 111
    sel_2 = 0; sel_1 = 0; sel_0 = 0; #10;
    $display("%4t |   %b     %b     %b  | %b%b%b%b%b%b%b%b",
             $time, sel_2, sel_1, sel_0,
             out_7,out_6,out_5,out_4,out_3,out_2,out_1,out_0);

    sel_2 = 0; sel_1 = 0; sel_0 = 1; #10;
    $display("%4t |   %b     %b     %b  | %b%b%b%b%b%b%b%b",
             $time, sel_2, sel_1, sel_0,
             out_7,out_6,out_5,out_4,out_3,out_2,out_1,out_0);

    sel_2 = 0; sel_1 = 1; sel_0 = 0; #10;
    $display("%4t |   %b     %b     %b  | %b%b%b%b%b%b%b%b",
             $time, sel_2, sel_1, sel_0,
             out_7,out_6,out_5,out_4,out_3,out_2,out_1,out_0);

    sel_2 = 0; sel_1 = 1; sel_0 = 1; #10;
    $display("%4t |   %b     %b     %b  | %b%b%b%b%b%b%b%b",
             $time, sel_2, sel_1, sel_0,
             out_7,out_6,out_5,out_4,out_3,out_2,out_1,out_0);

    sel_2 = 1; sel_1 = 0; sel_0 = 0; #10;
    $display("%4t |   %b     %b     %b  | %b%b%b%b%b%b%b%b",
             $time, sel_2, sel_1, sel_0,
             out_7,out_6,out_5,out_4,out_3,out_2,out_1,out_0);

    sel_2 = 1; sel_1 = 0; sel_0 = 1; #10;
    $display("%4t |   %b     %b     %b  | %b%b%b%b%b%b%b%b",
             $time, sel_2, sel_1, sel_0,
             out_7,out_6,out_5,out_4,out_3,out_2,out_1,out_0);

    sel_2 = 1; sel_1 = 1; sel_0 = 0; #10;
    $display("%4t |   %b     %b     %b  | %b%b%b%b%b%b%b%b",
             $time, sel_2, sel_1, sel_0,
             out_7,out_6,out_5,out_4,out_3,out_2,out_1,out_0);

    sel_2 = 1; sel_1 = 1; sel_0 = 1; #10;
    $display("%4t |   %b     %b     %b  | %b%b%b%b%b%b%b%b",
             $time, sel_2, sel_1, sel_0,
             out_7,out_6,out_5,out_4,out_3,out_2,out_1,out_0);

    // Конец симуляции
    $finish;
  end
endmodule
```

<div class="page"/>

Как и DX-2 дешифратор DX-3 прекрасно описывается через конструкцию **case**

```systemverilog
module DX_3_from_case (
	input  [2:0]       sel,
	output logic [7:0] out
);
always_comb begin
	case (sel)
		3'd0 : out = 8'b00000001;
		3'd1 : out = 8'b00000010;
		3'd2 : out = 8'b00000100;
		3'd3 : out = 8'b00001000;
		3'd4 : out = 8'b00010000;
		3'd5 : out = 8'b00100000;
		3'd6 : out = 8'b01000000;
		3'd7 : out = 8'b10000000;
	endcase
end
endmodule
```



**Пример 5. Чему равны входные пины дешифратора DX-3, если на его выходе зажегся 5 пин?**


<img src="media/DX-3_TASK.svg" style="width: 60%; height: auto;" />

<div class="page"/>

**Решение:**

По нашему правилу управления пинами:

$5_{10} = 101_{2} = 1 \cdot 2^{2} + 0 \cdot 2^{1} + 1 \cdot 2^{0} = sel[2] \cdot 2^{2} + sel[1] \cdot 2^{1} + sel[0]$

$sel[2] = 1$

$sel[1] = 0$

$sel[0] = 1$

<img src="media/DX-3_TASK_SOLUTION.svg" style="width: 60%; height: auto;" />

<div class="page"/>

## Реализация декодера к семисегментному индикатору

Чтобы у читателя не создавалось впечатление, что дешифратор - элемент, который не имеет применения "в жизни" приведем пример реализации декодера для вывода чисел на семисегментный индикатор (весьма часто применяется хотя бы в FPGA), фрагментом которого как раз и является дешифратор.


**Устройство семисегментного индикатора**

<img src="media/SEVEN_SEGM.png" style="width: 20%; height: auto;" />

Выходы **A**, **B**, **C**, **D**, **E**, **F**, **G** написаны в спецификации под конкретную FPGA.:




Из картинки выше, мы получили для каждого отображаемого числа значения выходов. Опишем теперь данную схему на System Verilog:


```systemverilog
module seven_segm_decoder (
	input [3:0] num,
	output a,
	output b,
	output c,
	output d,
	output e,
	output f,
	output g
);

logic [6:0] seven_segm;

assign a = seven_segm[0];
assign b = seven_segm[1];
assign c = seven_segm[2];
assign d = seven_segm[3];
assign e = seven_segm[4];
assign f = seven_segm[5];
assign g = seven_segm[6];

always_comb begin
	seven_segm = 7'd0;
	case (num)
		4'd1 : seven_segm = 7'b0000110;
		4'd2 : seven_segm = 7'b1011011;
		4'd3 : seven_segm = 7'b1001111;
		4'd4 : seven_segm = 7'b1100110;
		4'd5 : seven_segm = 7'b1101101;
		4'd6 : seven_segm = 7'b1111101;
		4'd7 : seven_segm = 7'b0000111;
		4'd8 : seven_segm = 7'b1111111;
		4'd9 : seven_segm = 7'b1101111;
		4'd0 : seven_segm = 7'b0111111;
	
	endcase
end

endmodule
```


**RTL viewer**

<img src="media/RTL_SEVEN_SEGM_NO_INV.png" style="width: 75%; height: auto;" />

<div class="page"/>


**Пример работы на FPGA (без инверторов)**

<img src="media/NO_INV_5.jpg" style="width: 90%; height: auto;" />

**Пример вывода **5** на FPGA**

Нужно понимать, что светодиоды загораются, если на них подать **0** (а мы схему проектировали под то, что **1** - горящий светодиод).

Также, у нас инвертированные входы на кнопках (нажатие кнопки подает **0**, а не **1**)

Решаются эти проблемы просто постановкой инверторов на входы и выходы:

```systemverilog
module seven_segm_decoder (
	input [3:0] num,
	output a,
	output b,
	output c,
	output d,
	output e,
	output f,
	output g
);
logic [6:0] seven_segm;

assign a = ~seven_segm[0];
assign b = ~seven_segm[1];
assign c = ~seven_segm[2];
assign d = ~seven_segm[3];
assign e = ~seven_segm[4];
assign f = ~seven_segm[5];
assign g = ~seven_segm[6];

always_comb begin
	seven_segm = 7'd0;
	case (num)
		4'd1 : seven_segm = 7'b0000110;
		4'd2 : seven_segm = 7'b1011011;
		4'd3 : seven_segm = 7'b1001111;
		4'd4 : seven_segm = 7'b1100110;
		4'd5 : seven_segm = 7'b1101101;
		4'd6 : seven_segm = 7'b1111101;
		4'd7 : seven_segm = 7'b0000111;
		4'd8 : seven_segm = 7'b1111111;
		4'd9 : seven_segm = 7'b1101111;
		4'd0 : seven_segm = 7'b0111111;
	endcase
end
endmodule
```

**RTL viewer**

<img src="media/RTL_SEVEN_SEGM_INV.png" style="width: 90%; height: auto;" />

<div class="page"/>

**Модуль, который записывается в FPGA**

Описание на System Verilog:

```systemverilog
module to_FPGA (
	output a,
	output b,
	output c,
	output d,
	output e,
	output f,
	output g,
	output h
);

assign h = 1'd0;

seven_segm_decoder DECODER_7_SEGM (
	.num(4'd5),
	.a(a),
	.b(b),
	.c(c),
	.d(d),
	.e(e),
	.f(f),
	.g(g)
);

endmodule
```

**Пример работы на FPGA (с инверторами)**

<img src="media/FPGA_5_CORRECT.jpg" style="width: 90%; height: auto;" />

<div class="page"/>

**Про задание num**

Изначально мы сигнал **num** задавали через прошивку FPGA, но хотелось бы не прошивать плату каждый раз, когда хочется поменять цифру на семисегментнике.

Для этого мы сделаем задание сигнала **num** через 4 кнопки на FPGA в двоичной форме.

Также, нужно не забывать про инвертирование сигналов (нажатие на кнопку = **0**):

```systemverilog
module to_FPGA (
	input num_0,
	input num_1,
	input num_2,
	input num_3,
	
	output a,
	output b,
	output c,
	output d,
	output e,
	output f,
	output g,
	output h
);

assign h = 1'd0;
wire [3:0] num = {~num_3, ~num_2, ~num_1, ~num_0};

seven_segm_decoder DECODER_7_SEGM (
	.num(num),
	.a(a),
	.b(b),
	.c(c),
	.d(d),
	.e(e),
	.f(f),
	.g(g)
);

endmodule
```
<div class="page"/>

**Пример работы загруженной схемы в FPGA**

**Кнопка 0** задает $2^0$


<img src="media/KEY_NUM_1.jpg" style="width: 90%; height: auto;" />

**Кнопка 1** задает $2^1$

<img src="media/KEY_NUM_2.jpg" style="width: 90%; height: auto;" />

<div class="page"/>

**Кнопка 2** задает $2^2$

<img src="media/KEY_NUM_4.jpg" style="width: 90%; height: auto;" />

**Кнопка 3** задает $2^3$

<img src="media/KEY_NUM_8.jpg" style="width: 90%; height: auto;" />

