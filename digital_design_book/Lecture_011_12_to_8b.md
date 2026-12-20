# Лекция 11. Пример реализации medium FSM (упаковщик байтов).

На вход подаётся поток 12-битных значений. 
Необходимо преобразовать поток в 8-битный без отправки пустых бит.
Интерфейс для входа и выхода vld/rdy. Данная задача возникает, например, при работе с встроенными в FPGA ADC/DAC.

### Пример

Пусть блок вначале пустой, и на вход последовательно поступают 12-битные значения a и b. Договоримся группировать старшие 4 бита сигналов a[11:8] и b[11:8] в один байт и отправлять его между младшими битами a и b.

![ZAT](./media/byte_pack.svg)

### Приблизительная временная диаграмма

Каждый 6-й такт блок получает новое число по 12-битной шине (это видно по поднятию vld_12b). Приёмник может получать байты с блока каждые 4 такта (через 3 такта после передачи поднимается rdy_8b и держится минимум 1 такт для осуществления передачи). Наш блок должен подавать сигналы vld_8b, rdy_12b и out_8b так, чтобы не останавливать передачу. Любой добавленный такт простоя со стороны блока нарушает равенство пропускных способностей $\frac{12\ бит}{6\ тактов}=\frac{8\ бит}{4\ такта}$. На практике период источника не 6, а порядка 1000 тактов, приёмник работает значительно быстрее источника, и задержка в работе блока не так критична.

![ZAT](./media/wavedrom_byte_pack.svg)

Буквами обозначены 4 бита, аналогично 16-ричной системе счисления. 

### Решение

Можно видеть, чётные и нечётные входные байты надо обрабатывать по-разному. Более того, на выходе есть три различных типа байт. Для управления схемами с числом состояний удобно реализовывать через КА.

Схеме необходимо хранить биты a[11:8] до получения следующего пакета и следующий пакет. Вводим 16-битный регистр buf_reg. Определим его содержимое. Пусть на вход подаются числа a, b, c. 

|#  | Вход      | Внутренний регистр                | Выход                 |
|---|---        |---                                |---                    |
|1  | invalid   | `'0`                              | invalid               |
|2  | a[11:0]   | `{4'b0000, a[11:8], a[7:0]}`      | `a[7:0]`              |
|3  | invalid   | `{4'b0000, a[11:8], a[7:0]}`      | invalid               |
|4  | b[11:0]   | `{b[11:8], a[11:8], b[7:0]}`      | `{b[11:8], a[11:8]}`  |
|5  | invalid   | `{b[11:8], a[11:8], b[7:0]}`      | `b[7:0]`              |
|6  | invalid   | `{b[11:8], a[11:8], b[7:0]}`      | invalid               |
|7  | c[11:0]   | `{b[11:8], c[11:8], c[7:0]}`      | `c[7:0]`              |

Дадим некоторые пояснения:
1. После сброса блок в нулевом состоянии.
1. Получили a. Сохраняем его целиком. В следующий такт отправляем его младшие биты.
1. После отправки младших бит ждём b.
1. Получаем b и сохраняем его полностью. a[7:0] отправлены, их можно перезаписать младшими битами b. Старшие биты a ждут отправки, поэтому старшие биты b записываются рядом. В этот момент внутренний регистр заполнен целиком, поэтому он именно 16-битный. В следующий такт начинаем отправлять особый байт, состоящий из старших битов a и b.
1. После отправки особого байта сразу отправляем младшие биты b. Возможно, тут придётся подождать приёмник, пока он переварит особый бит и сообщит о готовности.
1. После отправки младших бит b ждём следующее число c. Всё содержимое внутреннего регистра уже отправлено, его можно перезаписывать. По сути, блок вернулся в исходное  состояние.
1. Получаем c и действуем так же, как с числом a.

<div class="page"/>

Теперь можно переписать таблицу, пометив отправленные биты состоянием x (они не нужны, и можно перезаписывать).

|#  | Вход      | Внутренний регистр                | Выход                 |
|---|---        |---                                |---                    |
|1  | invalid   | `'x`                              | invalid               |
|2  | a[11:0]   | `{4'bx, a[11:8], a[7:0]}`         | `a[7:0]`              |
|3  | invalid   | `{4'bx, a[11:8], 8'bx}`           | invalid               |
|4  | b[11:0]   | `{b[11:8], a[11:8], b[7:0]}`      | `{b[11:8], a[11:8]}`  |
|5  | invalid   | `{4'bx, 4'bx, b[7:0]}`            | `b[7:0]`              |
|6  | invalid   | `'x`                              | invalid               |
|7  | c[11:0]   | `{4'bx, c[11:8], c[7:0]}`         | `c[7:0]`              |

### Выбираем состояния для автомата

Состояния выбираем на основе содержимого внутреннего регистра и отправляемых байтов:

- **EMPTY** - регистр пустой
- **SEND_1ST_BYTE** - в регистр записали первый пакет и начали передачу младших 8 бит
- **SEND_SPC_BYTE** - получаем второй пакет и отправляем старшие биты двух пакетов
- **SEND_3RD_BYTE** - после отправки старших бит отправляем младшие биты второго пакета, после отправки возвращаемся в состояние EMPTY

Соответственно, a[7:0] назовём первым байтом, {b[11:8], a[11:8]} - особым (вторым) и b[7:0] - третьим байтом.

Перенесём логику на временную диаграмму, показанную ранее. a=ABC, b=DEF, c=JHI. Добавим к показанным сигналам состояние внутреннего регистра и конечного автомата, а также сигналы trans_in и trans_out, соответствующие передаче и описывающиеся простым И от vld и rdy.

![ZAT](./media/wavedrom_byte_pack_internal.svg)

<div class="page"/>

Объявляем состояния **state**, вводим буферный регистр **buf_reg** и сигналы, соответствующие передаче данных на вход и выход. **buf_we** - сигнал управления записью в регистр.

```systemverilog
enum logic [1:0] {
    EMPTY          = 2'b00,
    SEND_1ST_BYTE  = 2'b01,
    SEND_SPC_BYTE  = 2'b10,
    SEND_3RD_BYTE  = 2'b11
} state, next_state;

logic [15:0] buf_reg;
logic [15:0] buf_next;

logic trans_in;
logic trans_out;

logic buf_we;

assign trans_in  = bus_12b_vld_i && bus_12b_rdy_o;
assign trans_out = bus_8b_rdy_i  && bus_8b_vld_o;
```


### Описываем логику переходов и управления. 

- Запись в буфер происходит, только когда на входе происходит передача данных (**trans_in**), при этом нельзя перезаписывать неотправленные данные.
- По умолчанию записывать будем в младшие биты буфера, однако после отправки первого байта нужно сформировать особый байт, для чего в состоянии **SEND_1ST_BYTE** старшие 4 бита сдвигаются.
- Из состояния "пусто" естественно выходить при записи. Повторная запись будет возможна только после отправки первого байта, что будет реализовано отдельно. Тем не менее, получение второго пакета  будет означать готовность второго и третьего байта, то есть, переход из **SEND_1ST_BYTE** в **SEND_SPC_BYTE** происходит по записи. Отправка второго и третьего байта будут завершаться при получении сигнала о чтении **trans_out**.

Логика переходов автомата (в упрощённом виде, без RST) будет выглядеть так:


<img src="./media/byte_pack_fsm.svg" style="width: 80%; height: auto;" />

Ниже описание автомата на verilog.

```systemverilog
always_comb begin
    buf_we = '0;
    next_state = state;
    bus_8b_o = buf_reg[7:0];
    buf_next = {buf_reg[15:12], bus_12b_i};
    case (state)
        EMPTY: begin
            if (trans_in) begin
                buf_we = '1;
                next_state = SEND_1ST_BYTE;
            end
        end
        SEND_1ST_BYTE: begin
            if (trans_in) begin
                buf_we = '1;
                buf_next = {bus_12b_i[11:8], buf_reg[11:8], bus_12b_i[7:0]};
                next_state = SEND_SPC_BYTE;
            end
        end
        SEND_SPC_BYTE: begin
            bus_8b_o = buf_reg[15:8];
            if (trans_out) begin
                next_state = SEND_3RD_BYTE;
            end

        end
        SEND_3RD_BYTE: begin
            if (trans_out) begin
                next_state = EMPTY;
            end
        end
    endcase
end

always_ff @(posedge CLK) begin
    if (RST)
        state <= EMPTY;
    else
        state <= next_state;
end
```

### Описываем логику чтения и записи

Получить пакет можно, когда буфер пуст, или после отправки первого байта. Также, чтобы сократить задержку при переходе в состояние **EMPTY**, можно сообщить о готовности сразу после отправки третьего байта, что из-за буфера на **bus_12b_rdy** следует делать в состоянии **SEND_3RD_BYTE**.  

```systemverilog
always_ff @(posedge CLK) begin
    if (RST) begin
        bus_12b_rdy_o <= '0;
    end else begin
        if (trans_in)
            bus_12b_rdy_o <= '0;
        else begin
            case (state)
                EMPTY:
                    bus_12b_rdy_o <= '1;
                SEND_1ST_BYTE: begin
                    if (trans_out)
                        bus_12b_rdy_o <= '1;
                end
                SEND_SPC_BYTE: begin
                    bus_12b_rdy_o <= '0;
                end
                SEND_3RD_BYTE: begin
                    if (trans_out)
                        bus_12b_rdy_o <= '1;
                end
            endcase
        end
    end
end
```

Логика отправки проще. Данные становятся действительными при получении и перестают быть такими при отправке. Исключение - состояние **SEND_SPC_BYTE**, в котором готовыми становятся сразу два байта, поэтому опускать **bus_8b_vld** не нужно. Логика записи требует учесть разрешение записи **buf_we** и особенности, формируемые конечным автоматом в **buf_next**.

```systemverilog
always_ff @(posedge CLK) begin
    if (RST) begin
        bus_8b_vld_o <= '0;
    end else begin
        if (trans_in)
            bus_8b_vld_o <= '1;
        else if (trans_out && (state != SEND_SPC_BYTE))
            bus_8b_vld_o <= '0;
    end
end

always_ff @(posedge CLK) begin
    if (RST)
        buf_reg <= '0;
    else if (buf_we)
        buf_reg <= buf_next;
end
```

### Полный код на verilog:

```systemverilog
module buf_12_to_8 (
    input  logic CLK,
    input  logic RST,

    input  logic [11:0] bus_12b_i,
    input  logic        bus_12b_vld_i,
    output logic        bus_12b_rdy_o,

    output logic [07:0] bus_8b_o,
    input  logic        bus_8b_rdy_i,
    output logic        bus_8b_vld_o
);

enum logic [1:0] {
    EMPTY          = 2'b00,
    SEND_1ST_BYTE  = 2'b01,
    SEND_SPC_BYTE  = 2'b10,
    SEND_3RD_BYTE  = 2'b11
} state, next_state;

logic [15:0] buf_reg;
logic [15:0] buf_next;

logic trans_in;
logic trans_out;

logic buf_we;

assign trans_in  = bus_12b_vld_i && bus_12b_rdy_o;
assign trans_out = bus_8b_rdy_i  && bus_8b_vld_o;

always_comb begin
    buf_we = '0;
    next_state = state;
    bus_8b_o = buf_reg[7:0];
    buf_next = {buf_reg[15:12], bus_12b_i};
    case (state)
        EMPTY: begin
            if (trans_in) begin
                buf_we = '1;
                next_state = SEND_1ST_BYTE;
            end
        end
        SEND_1ST_BYTE: begin
            if (trans_in) begin
                buf_we = '1;
                buf_next = {bus_12b_i[11:8], buf_reg[11:8], bus_12b_i[7:0]};
                next_state = SEND_SPC_BYTE;
            end
        end
        SEND_SPC_BYTE: begin
            bus_8b_o = buf_reg[15:8];
            if (trans_out) begin
                next_state = SEND_3RD_BYTE;
            end

        end
        SEND_3RD_BYTE: begin
            if (trans_out) begin
                next_state = EMPTY;
            end
        end
    endcase
end

always_ff @(posedge CLK) begin
    if (RST) begin
        bus_12b_rdy_o <= '0;
    end else begin
        if (trans_in)
            bus_12b_rdy_o <= '0;
        else begin
            case (state)
                EMPTY:
                    bus_12b_rdy_o <= '1;
                SEND_1ST_BYTE: begin
                    if (trans_out)
                        bus_12b_rdy_o <= '1;
                end
                SEND_SPC_BYTE: begin
                    bus_12b_rdy_o <= '0;
                end
                SEND_3RD_BYTE: begin
                    if (trans_out)
                        bus_12b_rdy_o <= '1;
                end
            endcase
        end
    end
end

always_ff @(posedge CLK) begin
    if (RST) begin
        bus_8b_vld_o <= '0;
    end else begin
        if (trans_in)
            bus_8b_vld_o <= '1;
        else if (trans_out && (state != SEND_SPC_BYTE))
            bus_8b_vld_o <= '0;
    end
end

always_ff @(posedge CLK) begin
    if (RST)
        buf_reg <= '0;
    else if (buf_we)
        buf_reg <= buf_next;
end

always_ff @(posedge CLK) begin
    if (RST)
        state <= EMPTY;
    else
        state <= next_state;
end

endmodule
```

### Результат симуляции

В тестбенче случайные числа в шестнадцатеричном формате передаются через блок. Отношение скоростей работы источника и приёмника такое же, как на картинках выше. Ниже несколько картинок разного масштаба.

Результат симуляции из GTKWave

![ZAT](./media/byte_pack_vcd_model_short.png)

Результат симуляции, переведённый в векторный формат для сравнения с теорией

![ZAT](./media/byte_pack_vcd2wd_short.svg)

<div class="page"/>

Та же картинка, что была в теории, для сравнения

![ZAT](./media/wavedrom_byte_pack_internal.svg)

В блоке, для которого этот упаковщик был нужен, приёмником выступает UART-передатчик, а на вход подаются данные, полученные с аналоговой схемы. В реальности смена данных происходит раз в сотни тактов (порядка 1000 для источника и 300 для приёмника), и временная диаграмма немного меняется.

![ZAT](./media/byte_pack_vcd_real.png)

Ниже сам тестбенч.

```systemverilog
`timescale 1ns / 1ps

module tb_12_to_8_bit;

localparam CLK_PERIOD = 20;       //ns
localparam NUM_CLK    = 2;       //time in clk periods when receiver is busy
localparam SIM_TIME   = 1000000;  //total sim time in ns (after rst goes down)
localparam SAMPLE_NEW = 6*CLK_PERIOD;    //new input goes to 12_to_8 every SAMPLE_NEW in ns 


shortreal HALF_CLK_PER = CLK_PERIOD / 2;


logic CLK_50;
logic RST;

logic to_rc;
logic from_rc;

logic tx_o;

initial begin
  $dumpfile("dump.vcd");
  $dumpvars();
  CLK_50  = 0;
  RST     = 1;
  sample_vld = 0;

  #25 RST = 0;
  #SIM_TIME;
  $finish(0); 

end


always begin
  #HALF_CLK_PER CLK_50  = ~CLK_50;
end

logic [11:0] sample_processed;
logic sample_vld;

always begin
  #SAMPLE_NEW sample_processed = $urandom_range(0, 4095);
  sample_vld = 1;
end

always @(posedge CLK_50) begin
  if (sample_fifo_rdy)
    sample_vld = 0;
end

logic [01:0] send_rdy;
logic [07:0] byte_packed;
logic        sample_fifo_rdy;
logic        uart_rdy;
logic        byte_vld;

buf_12_to_8 byte_packer (
    .CLK(CLK_50),
    .RST(RST),
    .bus_12b_i(sample_processed),
    .bus_12b_vld_i(sample_vld),
    .bus_12b_rdy_o(sample_fifo_rdy),
    .bus_8b_o(byte_packed),
    .bus_8b_rdy_i(uart_rdy),
    .bus_8b_vld_o(byte_vld)
);

logic [7:0] received_value;

receiver #(
  .NUM_CLK(NUM_CLK)
) UART (
  .bus_8b_i(byte_packed),
  .bus_8b_vld_i(byte_vld),
  .bus_8b_rdy_o(uart_rdy),
  .CLK(CLK_50),
  .RST(RST),
  .received_value(received_value)
);

endmodule



// tb unit that can receive 8 bit input every NUM_CLK periods
// vld-rdy interface with extra delay in other words

module receiver #(
  parameter NUM_CLK = 0
) (
  input  logic [7:0] bus_8b_i,
  input  logic bus_8b_vld_i,
  output logic bus_8b_rdy_o,
  input  logic CLK,
  input  logic RST,
  output logic [7:0] received_value
);

logic [$clog2(NUM_CLK):0] cnt;
logic trans;
assign trans = bus_8b_rdy_o && bus_8b_vld_i;

always @(posedge CLK) begin
  if (RST || trans || (cnt == NUM_CLK)) 
    cnt <= '0;
  else if (~bus_8b_rdy_o)
    cnt <= cnt + 1;
end

always @(posedge CLK) begin
  if (RST || trans)
    bus_8b_rdy_o <= '0;
  else begin
    if (cnt == NUM_CLK)
      bus_8b_rdy_o <= '1;
    else begin
      if (trans)
        bus_8b_rdy_o <= '0;
    end 
  end
end

always @(posedge CLK) begin
  if (RST)
    received_value <= '0;
  else begin
    if (trans)
      received_value <= bus_8b_i;
  end
end
endmodule
```


### Синтез под FPGA

RTL viewer в Quartus хорош тем, что наглядно визуализирует схему. Можно видеть, что наш FSM - настоящий, и программа его распознаёт.

![ZAT](./media/fpga.png)

В реальности диаграмма переходов конечного автомата несколько больше, чем та, что была выше, потому что мы не учитывали переходы при сбросе. Тем не менее, логика сохранилась. Несколько усложнились условия переходов, выведенные в таблице.

![ZAT](./media/fpga_fsm.png)

<img src="./media/fpga_fsm_2.png" style="width: 70%; height: auto;" />


### Синтез под ASIC

В инструменте синтеза под ASIC FSM в явном виде не отображается. Вместо большого количества мультиплексоров, как в FPGA, здесь много ячеек OAI. То есть, они здесь достаточно эффективны.

![ZAT](./media/asic.png)
