# Лекция 10. Простые FSM

### Введение

FSM (Finite State Machines, конечные автоматы, next state logic) является отдельным и довольно распространенным методом описания цифровых блоков на System Verilog. Применяется данный метод как для описания интерфейсов (UART, SPI, I2C, USB и тд), так и для решения других задач, где без применения метода проектирования блока как конечного автомата необходимо сильно напрягать мозги (а значит, с большой вероятностью допустить ошибку).

Данная тема несколько сложна в изложении в том плане, что вокруг нее построено довольно много теории, которая вроде бы и необходима, а вроде бы ее можно и опустить, потому как она особо не влияет при описании FSM на языке System Verilog. Так что именно поэтому автор пойдет не сильно академичным путем и скажет, что конечные автоматы являются просто методом/стилем описания блоков, которые на каком-то уровне абстракции можно представить как некие состояния с условиями перехода между ними.

То есть, если мы задачу привели к виду, в котором можно явно выделить состояния (которые мы как-то определили) и переходы между ними (условия на которые мы тоже явно определили), то мы можем решить ее с помощью метода описания схем как конечных автоматов. В итоге, данная абстракция практически всю "математическую" сложность скидывает на проектирование графа переходов FSM (визуальное отображение состояний и переходов между ними), что позволяет упростить написание кода на RTL.

Ниже представлен "типичный" граф переходов FSM:

<img src="media/FSM_CONCEPTUAL_SCHEM.svg" style="width: 65%; height: auto;" />

<div class="page"/>

Типичная структура того, что мы называем FSM в RTL (то есть, реализация графа переходов) выглядит как:

```systemverilog

// Логика переходов между состояниями

always_comb begin
	case (state)
		INITIAL : next_state = (condition_1) ? STATE_1 : INITIAL;
			...
			...
		STATE_3 : next_state = (condition_4) ? STATE_1 : STATE_3;
		
	endcase
end

//Изменение по clk состояния автомата на следующее

always_ff @(posedge clk) begin
	if (rst) state <= INITIAL;
	else     state <= next_state;
end
```

Из-за объемности темы FSM авторы приняли решение разделить данную тему на несколько лекций (потому как те же интерфейсы являются все-таки отдельным подвидом конечных автоматов с определенной спецификой), и в этой лекции мы рассмотрим примеры реализации простых FSM, на которых читатель (как авторы надеятся) осознает как их концепцию, так и способ реализации.

## Примеры реализаций различных FSM

### Пример 1. Трехбитный счетчик

Рассмотрим построение с помощью концепции FSM обычного счетчика (хотя некоторые люди и ругаются на данный пример, автор считает его весьма хорошим для начала ознакомления с FSM).

Итак, нам нужен счетчик, который считает с 0 до 7 с сигналом синхронного сброса rst. В качестве состояний будем использовать само число (num).

```systemverilog
logic [2:0] state;
logic [2:0] next_state;
localparam ZERO = 3'd0, ONE = 3'd1, TWO = 3'd2, THREE = 3'd3, FOUR = 3'd4, FIVE = 3'd5, SIX = 3'd6, SEVEN = 3'd7;
```

<div class="page"/>


Для начала, построим диаграмму переходов между состояниями (без учета сброса):

<img src="media/COUNTER_FULL_FSM.svg" style="width: 70%; height: auto;" />


Далее реализуем логику перехода между состояниями для счетчика:

```systemverilog
always_comb begin
	case (state)
		ZERO  : next_state = ONE;
		ONE   : next_state = TWO;
		TWO   : next_state = THREE;
		THREE : next_state = FOUR;
		FOUR  : next_state = FIVE;
		FIVE  : next_state = SIX;
		SIX   : next_state = SEVEN;
		SEVEN : next_state = ZERO;
	endcase
end
```

И, наконец, завершающая часть в виде "перекидывания" **next_state** в **state**:

```systemverilog
always_ff @(posedge clk) begin
	if (rst) state <= ZERO;
	else     state <= next_state;
end
```

<div class="page"/>

Таким образом, получаем счетчик, реализованный по методике FSM:

```systemverilog
module counter_as_FSM (
	input              clk,
	input              rst,
	output logic [2:0] num
);

logic [2:0] state;
logic [2:0] next_state;
localparam ZERO = 3'd0, ONE = 3'd1, TWO = 3'd2, THREE = 3'd3, FOUR = 3'd4, FIVE = 3'd5, SIX = 3'd6, SEVEN = 3'd7;

always_comb begin
	case (state)
		ZERO  : next_state = ONE;
		ONE   : next_state = TWO;
		TWO   : next_state = THREE;
		THREE : next_state = FOUR;
		FOUR  : next_state = FIVE;
		FIVE  : next_state = SIX;
		SIX   : next_state = SEVEN;
		SEVEN : next_state = ZERO;
	endcase
end

always_ff @(posedge clk) begin
	if (rst) state <= ZERO;
	else     state <= next_state;
end

assign num = state;

endmodule
```

Ниже приведена симуляция данного счетчика:

<img src="media/COUNTER_AS_FSM_SIM.png" style="width: 100%; height: auto;" />


Однако понятно, что реализовывать счетчик такой методикой несколько избыточно (хотя и возможно, что и было продемонстрировано выше). Рассмотрим теперь более "практическую" задачу на FSM, где без реализации данного подхода возможно избыточное добавление DFF.

<div class="page"/>

### Пример 2. Детектор входной последовательности **110011**


Заведем некие состояния схемы, переключаться между которыми она будет благодаря входному биту a, и сделать так, чтобы последнее состояние достигалось при последовательности входной 110011. Смысл состояний – сколько битов у последовательности подряд соответствуют 110011.

1) Perv_yes (1) = 1
2) Vtor_yes (2) = 11
3) Tret_yes (3) = 011
4) Chetv_yes (4) = 0011
5) Pyat_yes (5) = 10011
6) Six_yes (full) = 110011

Ниже приведено описание данных состояний на System Verilog:

```systemverilog
localparam    IDLE = 3'd0,  // ожидание
              perv_yes = 3'd1,  // детектирован  1 верный элемент
              vtor_yes = 3'd2,  // детектировано 2 верных элемента
              tret_yes = 3'd3,  // детектировано 3 верных элемента
              chetv_yes = 3'd4,  // детектировано 4 верных элемента
              pyat_yes =  3'd5, // детектировано 5 верных элементов
              six_yes = 3'd6;  // детектировано 6 верных элементов (вся последовательность)
```

Логику перехода между состояниями построим на основе детектирования последовательности. Диаграмма состояний FSM представлена ниже:

<img src="media/FSM_DETECTOR_FULL.svg" style="width: 60%; height: auto;" />

<div class="page"/>

Реализуем логику перехода между состояниями для детектора последовательности:

```systemverilog
always_comb begin
  case (state)
      IDLE: new_state = (a) ? perv_yes : IDLE;
		perv_yes: new_state = (a) ? vtor_yes : IDLE;
		vtor_yes: new_state = (~a) ? tret_yes : vtor_yes;
		tret_yes: new_state = (~a) ? chetv_yes : perv_yes; 
		chetv_yes: new_state = (a) ? pyat_yes : IDLE;
		pyat_yes: new_state = (a) ? six_yes : IDLE;
		six_yes: new_state = (a) ? vtor_yes : tret_yes;
		default: new_state = IDLE;
    endcase
end
```

И, наконец, завершающая часть в виде "перекидывания" **new_state** в **state**, а также определение выхода детектирования последовательности (будем выводить 1, если FSM находится в состоянии six_yes)

```systemverilog
always_ff @(posedge clk) begin
    if (rst) state <= IDLE;
    else     state <= new_state;
end
  
assign detected = (state == six_yes);

```

Таким образом, получаем детектор последовательности, реализованный по методике FSM:

```systemverilog
module find_sequence_FSM (
  input  clk,
  input  rst,
  input  a,
  output detected
);

localparam IDLE      = 3'd0,
			  perv_yes  = 3'd1,
			  vtor_yes  = 3'd2,
			  tret_yes  = 3'd3,
			  chetv_yes = 3'd4,
			  pyat_yes  =  3'd5,
			  six_yes   = 3'd6;

logic [2:0] state;
logic [2:0] new_state;
  
always_comb begin
  case (state)
      IDLE: new_state = (a) ? perv_yes : IDLE;
		perv_yes: new_state = (a) ? vtor_yes : IDLE;
		vtor_yes: new_state = (~a) ? tret_yes : vtor_yes;
		tret_yes: new_state = (~a) ? chetv_yes : perv_yes; 
		chetv_yes: new_state = (a) ? pyat_yes : IDLE;
		pyat_yes: new_state = (a) ? six_yes : IDLE;
		six_yes: new_state = (a) ? vtor_yes : tret_yes;
		default: new_state = IDLE;
    endcase
end
  
always_ff @(posedge clk) begin
    if (rst) state <= IDLE;
    else     state <= new_state;
end
  
assign detected = (state == six_yes);

endmodule
```

Симуляция работы данного автомата приведена ниже:

<img src="media/DETECT_110011_SIM.png" style="width: 100%; height: auto;" />



### Пример 3. Tower keeper

Представьте себе частную двухэтажную библиотеку. Чтобы перемещаться между этажами, её эксцентричный владелец установил небольшой лифт. Ваша задача — спроектировать "мозг" этого лифта. Система должна быть достаточно умной, чтобы не просто двигаться вверх-вниз, а реагировать на вызовы с этажей и безопасно доставлять своего единственного пассажира.


Лифт должен:

1. Стоять на любом из этажей с открытыми дверьми и ждать, пока в нем не нажмут кнопку.
2. Ехать вверх или вниз. (зависит от того, на каком этаже сам лифт)
3. Реагировать на вызовы с этажей.
4. Открывать и закрывать двери.

От чего "Мозг" получает информацию?

1. От кнопок, которые располагаются на этажах
2. Т.к в условии задачи сказано, что система должна быть умной, чтобы реагировать на вызовы этажей - логично предположить, что на этажах располагаются сенсоры. От них он и получает информацию.

<div class="page"/>

Таким образом, мы определили входные порты блока:

```systemverilog
input clk,
input rst,
input request_F1,
input request_F2,
input sensor_F1,
input sensor_F2,
```

Удобно так же определиться с основным функционалом нашего "Мозга":
1. Он должен управлять дверьми
2. Указывать мотору, двигаться вверх или вниз.
3. Т.к в условии задачи сказано, что система должна быть умной, чтобы реагировать на вызовы этажей - логично предположить, что на этажах располагаются сенсоры, получая сигнал от которых, лифт останавливается и открывает двери.

Таким образом, мы определили выходные порты блока:

   ```systemverilog
  output reg motor_up,
  output reg motor_down,
  output reg door_open
   ```


После того, как мы поставили задачу и определились с входными/выходными пинами нашего лифта, необходимо определиться и с основными состояниями конечного автомата.

1. Он ждет на первом этаже. Это первое состояние.
2. Лифт едет на второй этаж. Это второе состояние.
3. Лифт ждет на втором этаже. Это третье состояние.
4. Лифт едет на первый этаж. Это четвертое состояние.

Опишем данные состояния на System Verilog:

```systemverilog
localparam IDLE_F1     = 2'd0;
localparam moving_up   = 2'd1;
localparam IDLE_F2     = 2'd2;
localparam moving_down = 2'd3;
reg [1:0] state, next_state;
```

<div class="page"/>

После решения всех этих вопросов, можно переходить к описанию логики состояний нашего конечного автомата. Он должен:

1.По дефолту находится на одном из этажей (автор выбрал первый этаж). 

```systemverilog
    default: next_state = IDLE_F1;
```

2.Быть в состоянии движения при получении запроса с этажа (если запрос с 2 этажа (и лифт на 1 этаже), то лифт должен подняться, а если с 1 этажа запрос (и лифт на 2 этаже), то опуститься).

```systemverilog
   IDLE_F1     : if (request_F2) next_state = moving_up;
   IDLE_F2     : if (request_F1) next_state = moving_down;
```

3.Лифт должен остановиться при получении сигнала от сенсора

```systemverilog
   moving_up   : if (sensor_F2)  next_state = IDLE_F2;
   moving_down : if (sensor_F1)  next_state = IDLE_F1;
```

В виде таблицы перехода состояний FSM данный автомат можно представить как:


| Текущее состояние | Конечное состояние | Условие |
| :---: | :---: | :---: |
| IDLE_F1     | IDLE_F1     | `~request_F2` |
|IDLE_F1      | moving_up   | `request_F2` |
| IDLE_F2     | IDLE_F2     | `~request_F1` |
| IDLE_F2     | moving_down | `request_F1` |
| moving_down | IDLE_F1     |`sensor_F1`|
| moving_down | moving_down | `~sensor_F1` |
| moving_up   | IDLE_F2     | `sensor_F2` |
| moving_up   |moving_up    |`~sensor_F2 `|

<div class="page"/>

В виде диаграммы состояний FSM данный автомат можно представить как:

<img src="media/TOWER_KEEPER_FSM.svg" style="width: 50%; height: auto;" />


Перейдем к описанию логики выходов.

1.Находясь в состоянии движения, двигатель должен поднимать или опускать лифт.

2.Находясь в состоянии ожидания, двери лифта должны быть открыты.


```systemverilog
always @(*) begin
	motor_up = 1'b0;
	motor_down = 1'b0;
	door_open = 1'b0;
	case (state) 
		 moving_up   : motor_up   = 1'b1;
		 IDLE_F2     : door_open  = 1'b1;
		 moving_down : motor_down = 1'b1;
		 IDLE_F1     : door_open  = 1'b1;
   endcase
end
endmodule
```

<div class="page"/>

Ниже приведено описание данного конечного автомата на System Verilog:

```systemverilog
module tower_keeper_moore(
	input clk,
	input rst,
	input request_F1,
	input request_F2,
	input sensor_F1,
	input sensor_F2,
	output reg motor_up,
	output reg motor_down,
	output reg door_open
);

localparam IDLE_F1     = 2'd0;
localparam moving_up   = 2'd1;
localparam IDLE_F2     = 2'd2;
localparam moving_down = 2'd3;

reg [1:0] state, next_state;

always @(*) begin
      next_state = state;
        case(state) 
	          IDLE_F1      : if (request_F2) next_state = moving_up;
	           moving_up   : if (sensor_F2)  next_state = IDLE_F2;
	           IDLE_F2     : if (request_F1) next_state = moving_down;
	           moving_down : if (sensor_F1)  next_state = IDLE_F1;
		endcase
end

always @(posedge clk) begin
      if (rst) state <= IDLE_F1;
      else 	   state <= next_state;
end

always @(*) begin
	motor_up = 1'b0;
	motor_down = 1'b0;
	door_open = 1'b0;
    case (state) 
		 moving_up   : motor_up   = 1'b1;
		 IDLE_F2     : door_open  = 1'b1;
		 moving_down : motor_down = 1'b1;
		 IDLE_F1     : door_open  = 1'b1;	 
	endcase
end
endmodule
```

<div class="page"/>
	
При синтезе в Quartus мы можем открыть RTL viewer и наблюдать явно выделенный конечный автомат (желтая коробка):

<img src="media/TK_moore_RTL.png" style="width: 100%; height: auto;" />

Также, можем посмотреть на таблицу и диаграмму состояний и проверить их на совпадение с техническим заданием:

<img src="media/TK_more.png" style="width: 100%; height: auto;" />




**Тестирование Tower Keeper**

Для тестирования мы будем использовать тестбенч, который был ранее написан нашей командой. Тестировать будем в программе modelsim

```systemverilog
 `timescale 1ns / 1ps
module tb_tower_keeper;
  logic clk;
  logic rst;
  logic req_F1;
  logic req_F2;
  logic sens_F1;
  logic sens_F2;
  logic motor_up;
  logic motor_down;
  logic door_open;

  tower_keeper_moore DUT (
    .clk(clk),
    .rst(rst),
    .request_F1(req_F1),
    .request_F2(req_F2),
    .sensor_F1(sens_F1),
    .sensor_F2(sens_F2),
    .motor_up(motor_up),
    .motor_down(motor_down),
    .door_open(door_open)
  );

  initial begin
    clk = 0;
    forever #5 clk = ~clk;
  end
  initial begin
    $dumpfile("elevator.vcd");
    $dumpvars(0, tb_tower_keeper);
    rst = 1;
    req_F1 = 0; req_F2 = 0;
    sens_F1 = 0; sens_F2 = 0; 
    repeat(5) @(posedge clk);
    rst = 0;

    // --- СЦЕНАРИЙ 1: Поездка на 2 этаж ---
    @(posedge clk);
    req_F2 = 1; 
    @(posedge clk);
    req_F2 = 0; 
    // Теперь ждем реакции мотора
    wait(motor_up == 1); 
    repeat(10) @(posedge clk); 
    // Лифт доехал до датчика 2 этажа
    sens_F2 = 1; 
    @(posedge clk); 
    sens_F2 = 0; // Лифт проехал датчик и встал (или датчик сработал импульсно)
    // Проверка: Мотор должен встать, двери открыться
    @(posedge clk); // Даем такт на реакцию
    // Пауза "на этаже" (пассажир выходит)
    repeat(10) @(posedge clk);

    // --- СЦЕНАРИЙ 2: Возвращение на 1 этаж ---
    @(posedge clk);
    req_F1 = 1;
    @(posedge clk);
    req_F1 = 0;
    wait(motor_down == 1);
    repeat(10) @(posedge clk); // Едем вниз
    sens_F1 = 1;
    @(posedge clk);
    sens_F1 = 0;
    @(posedge clk);
    $finish;
  end

  initial begin
    $monitor("Time=%0t | State=%d | UP=%b DWN=%b DOOR=%b | Req F2=%b Sens F2=%b", 
             $time, DUT.state, motor_up, motor_down, door_open, req_F2, sens_F2);
  end
endmodule
```


Результаты симуляции приведены ниже: 

<img src="media/TK_moore_tb.png" style="width: 100%; height: auto;" />

