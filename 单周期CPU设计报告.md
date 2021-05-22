## Lab04 单周期CPU设计

### 数据通路设计

采用代码的方式进行设计Datapath：

```verilog
module DataPath(
    input wire clk,
    input wire rst,
    input wire [31:0] inst_field,
    input wire [31:0] Data_in,
    input wire [2:0] ALU_Control,
    input wire [1:0] ImmSel,
    input wire [1:0] MentoReg,
    input wire ALUSrc_B,
    input wire Jump,
    input wire Branch,
    input wire RegWrite,
    
    output wire[31:0] PC_out,
    output wire[31:0] Data_out,
    output wire[31:0] ALU_out
    );
    
    // 产生立即数
    wire [31:0] Immediate_number;
    ImmGen ImmGen1(
        .ImmSel(ImmSel),
        .inst_field(inst_field),
    
        .Imm_out(Immediate_number)
        );

    // 从寄存器中读取内容
    wire [31:0]Reg_read1,Reg_read2,Reg_write;
    regs regs1 (
        .clk(clk),
        .rst(rst),
        .RegWrite(RegWrite),
        .Rs1_addr(inst_field[19:15]),
        .Rs2_addr(inst_field[24:20]),
        .Wt_addr(inst_field[11:7]),    
        .Wt_data(Reg_write),     //选的: Mem/ALU/跳转

        .Rs1_data(Reg_read1),
        .Rs2_data(Reg_read2)
    );
    //选择ALU的 加数
    wire [31:0] ALU_add2;
    MUX2T1_32 MUX2T1_32_0(
        .s(ALUSrc_B),
        .I0(Reg_read2),
        .I1(Immediate_number),

        .o(ALU_add2)
    );

    //ALU
    wire ALU_zero;
    wire [31:0] ALU_Result;
    ALU ALU1(
        .A(Reg_read1),
        .B(ALU_add2),
        .ALU_operation(ALU_Control),

        .res(ALU_Result),   
        .zero(ALU_zero)
    );

    // PC
    wire [31:0] PC_current,PC_next;
    REG32 REG321(
        .clk(clk),
        .rst(rst),
        .CE(1),   //enable
        .D(PC_next),

        .Q(PC_current)
    );

    //判断是否需要branch/jal
    wire Is_branch;
    wire [31:0] PC_next_1;
    assign Is_branch = Branch & ALU_zero;
    MUX2T1_32 MUX2T1_32_1(
        .s(Branch),     
        .I0(PC_current+4),     
        .I1(PC_current+Immediate_number), //可以这么写吗

        .o(PC_next_1)
    );
    MUX2T1_32 MUX2T1_32_2(
        .s(Jump),
        .I0(PC_next_1),
        .I1(PC_current+Immediate_number), 

        .o(PC_next)
    );

    MUX4T1_32 MUX4T1_32_1(
        .s(MentoReg),
        .I0(ALU_Result),
        .I1(Data_in),
        .I2(PC_current+4),
        .I3(PC_current+4),

        .o(Reg_write)
    );
    //输出
    assign ALU_out = ALU_Result;
    assign PC_out = PC_current;
    assign Data_out = Reg_read2;    
endmodule
```

其中还需要用到其他的模块，也全部使用代码进行设计。

```verilog
module ImmGen(
    input wire [1:0] ImmSel,
    input wire [31:0] inst_field,
    output reg [31:0] Imm_out
    );
    
    always @(*) begin
        case (ImmSel)
            2'b00: Imm_out = {{20{inst_field[31]}},inst_field[31:20]}; //addi\lw(I)
            2'b01: Imm_out = {{20{inst_field[31]}},inst_field[31:25],inst_field[11:7]}; //sw(s)
            2'b10: Imm_out = {{19{inst_field[31]}},inst_field[31],inst_field[7],inst_field[30:25],inst_field[11:8],1'b0};    //beq(b)
            2'b11: Imm_out = {{11{inst_field[31]}},inst_field[31],inst_field[19:12],inst_field[20],inst_field[30:21],1'b0};    //jal(j)
        endcase
    end
endmodule

module regs(
    input clk,rst,RegWrite,
    input [4:0] Rs1_addr,Rs2_addr,Wt_addr,    
    input [31:0] Wt_data,
    output [31:0] Rs1_data,Rs2_data
    );
    reg [31:0] register [1:31];
    integer i;
    
    assign Rs1_data = (Rs1_addr==0)?0:register[Rs1_addr];
    assign Rs2_data = (Rs2_addr==0)?0:register[Rs2_addr];
    
    always @(posedge clk or posedge rst) begin
        if (rst==1) for (i=1;i<32;i=i+1) register[i]<=0;
        else if ((Wt_addr!=0) && (RegWrite==1))
            register[Wt_addr] <= Wt_data;
    end
endmodule

module MUX2T1_32(
    input [31:0]I0,
    input [31:0]I1,
    input s,
    output [31:0]o
    );
    
    assign o = s?I1:I0;
endmodule

module ALU(
    input [31:0] A,
    input [31:0] B,
    input [2:0] ALU_operation,
    output reg [31:0] res,
    output reg zero
    );
    
    always @(*) begin
        case (ALU_operation[2:0]) 
        3'b000: 
            res = A & B;
        3'b001:
            res = A | B;
        3'b010:
            res = A + B;
        3'b110:
            res = A - B; 
        3'b111:
            res = (A<B)?1:0;
        3'b100: 
            res = ~(A | B);
        3'b101:
            res = A >> B[4:0];
        3'b011:
            res = A ^ B;     
        endcase
        zero = res==0?1:0;
    end
endmodule

module REG32(
    input clk,
    input rst,
    input CE,   //enable
    input [31:0] D,
    output reg [31:0] Q
    );
    
    always @(posedge clk or posedge rst) begin
        if (rst==1) Q<=0;
        else if (CE==1) Q<=D;
    end
        
endmodule

module MUX2T1_32(
    input [31:0]I0,
    input [31:0]I1,
    input s,
    output [31:0]o
    );
    
    assign o = s?I1:I0;
endmodule

module MUX4T1_32(
    input [31:0]I0,
    input [31:0]I1,
    input [31:0]I2,
    input [31:0]I3,
    input [1:0] s,
    output reg [31:0] o
    );

    always @(*) begin
        case (s)
            2'b00: o=I0;
            2'b01: o=I1;
            2'b10: o=I2;
            2'b11: o=I3;
        endcase
    end
endmodule
```

#### 测试

仿真代码如下，测试一段程序

```verilog
`timescale 1ns / 1ps
/** 
start:
    addi a0,x0,2
    add a1,a0,a0
    xor a1,a0,a0
    sw a0,0(a0)
    lw a0,0(a0)
    beq x0,x0,next
    add x0,x0,x0
next:
    jal start
**/

module datapath_sim(
    output wire [31:0] Addr_out,
    output wire [31:0] Data_out,
    output wire [31:0] PC_out
    );
    reg clk,rst;
    reg [31:0] Data_in;
    reg [31:0] inst_in;

    wire ctrl_Jump,ctrl_Branch,ctrl_MemRW,ctrl_RegWrite,ctrl_CPU_MIO,ctrl_ALU_src_B;
    wire [1:0] ctrl_MemtoReg;
    wire [1:0] ctrl_Immsel;
    wire [2:0] ctrl_ALU_Control;
    
    SCPU_ctrl SCPU_ctrl_ins(
        .OPcode(inst_in[6:2]),     //Instruction[6:2]
        .Fun3(inst_in[14:12]),       //Instruction[14:12]
        .Fun7(inst_in[30]),             //Instruction[30]
        .MIO_ready(MIO_ready),
    
        .ImmSel(ctrl_Immsel),
        .ALU_Control(ctrl_ALU_Control),
        .MemtoReg(ctrl_MemtoReg),
        .ALU_src_B(ctrl_ALU_src_B),   
        .Jump(ctrl_Jump),
        .Branch(ctrl_Branch),
        .MemRW(ctrl_MemRW),
        .RegWrite(ctrl_RegWrite),
        .CPU_MIO(ctrl_CPU_MIO)
    );

    DataPath DataPath_ins(
        .ALUSrc_B   (ctrl_ALU_src_B),
        .ALU_Control(ctrl_ALU_Control),
        .Branch     (ctrl_Branch),
        .ImmSel     (ctrl_Immsel),
        .Jump       (ctrl_Jump),
        .MentoReg   (ctrl_MemtoReg),
        .RegWrite   (ctrl_RegWrite),
        .clk(clk),      .rst(rst),
        .Data_in    (2),
        .inst_field (inst_in),

        .ALU_out(Addr_out),
        .Data_out(Data_out),
        .PC_out(PC_out)
    );
    
    initial begin
        rst = 1;
        Data_in = 0;
        #20;
        rst = 0;
        inst_in = 32'h00200513;
        #40;
        inst_in = 32'h00A505B3;
        #40;
        inst_in = 32'h00A545B3;
        #40;
        inst_in = 32'h00A52023;
        #40;
        inst_in = 32'h00052503;
        #40;
        inst_in = 32'h00000463;
        #40;
        inst_in = 32'h00000033;
        #40;
        inst_in = 32'hFE5FF0EF;
        #40;
    end;

    always begin
        clk = 1;
        #20;
        clk = 0;
        #20;
    end;
            
endmodule

```

我们首先对算数指令进行仿真，执行的指令如下。可以从addr_out看出指令的结果正确。

```
start:
	addi a0,x0,2
    add a1,a0,a0
    xor a1,a0,a0
```


然后测试sw和lw指令。由于仿真只是对datapath的仿真，没有Data Memory，所以我直接让data_in参数传递固定值2,可以看到行为复合预期。

```
sw a0,0(a0)
lw a0,0(a0)
```


最后测试跳转指令，beq和jal。我本来以为我的程序出了问题，不过仔细一想，因为这是仿真，所以我程序的行为是正确的。jal没有跳转到00的原因是我其实人为的添加了一条指令在jal之前，把他的PC+4了，所以返回的也不对。我

```
    beq x0,x0,next
    add x0,x0,x0
next:
    jal start
```

故综上，程序的功能大概实现了。

### 控制单元设计

虽然编码是指令集设计的精髓，但是对于编程来说又难以记忆，容易出现错误。所以采用了大量parameter。

```verilog
module SCPU_ctrl(
    input [4:0] OPcode,     //Instruction[6:2]
    input [2:0] Fun3,       //Instruction[14:12]
    input Fun7,             //Instruction[30]
    input MIO_ready,
    
    output reg [1:0] ImmSel,
    output reg [2:0] ALU_Control,
    output reg [1:0] MemtoReg,
    output reg ALU_src_B,   //
    output reg Jump,Branch,MemRW,RegWrite,CPU_MIO
    );
    
    parameter 
        B_opcode=5'b11000,      //beq,bne,bge
        R_opcode=5'b01100,      //add,sub.or,and,xor
        S_opcode=5'b01000,      //sd,sw,
        L_opcode=5'b00000,      //ld,lw
        JAL_opcode=5'b11011,    //jal
        I_opcode = 5'b00100;    //addi,slti,xori,ori,andi
    parameter                   // for ALU_SrcB
        REG_choose = 0,
        IMM_choose = 1;
    parameter                   // for ALU_Control
        AND_choose = 3'b000,
        OR_choose  = 3'b001,
        ADD_choose = 3'b010,
        SUB_choose = 3'b110,
        SLTI_choose =3'b111,
        NOR_choose = 3'b100,
        SRL_choose = 3'b101,
        XOR_choose = 3'b011; 

    always @(*) begin
        case (OPcode)
            L_opcode: ImmSel <= 2'b00;
            I_opcode: ImmSel <= 2'b00;
            S_opcode: ImmSel <= 2'b01;
            B_opcode: ImmSel <= 2'b10;
            JAL_opcode: ImmSel <= 2'b11;
            //R_opcode: don't care
            default: ImmSel <= 2'b00;
        endcase
        
        // case
        case (OPcode)
            B_opcode: ALU_Control <= SUB_choose;
            S_opcode: ALU_Control <= ADD_choose;
            L_opcode: ALU_Control <= ADD_choose;
            I_opcode:
                case (Fun3)
                    3'b000: ALU_Control <= ADD_choose;
                    3'b010: ALU_Control <= SLTI_choose;
                    3'b100: ALU_Control <= XOR_choose;
                    3'b110: ALU_Control <= OR_choose;
                    3'b111: ALU_Control <= AND_choose;
                    3'b101: ALU_Control <= SRL_choose;
                    default: ALU_Control <= ADD_choose;
                endcase
            R_opcode:
                case (Fun3)
                    3'b000: ALU_Control <= (Fun7==0)?ADD_choose:SUB_choose;
                    3'b010: ALU_Control <= SLTI_choose;
                    3'b100: ALU_Control <= XOR_choose;
                    3'b110: ALU_Control <= OR_choose;
                    3'b111: ALU_Control <= AND_choose;
                    3'b101: ALU_Control <= SRL_choose;
                    default: ALU_Control <= ADD_choose;
                endcase
            //JAL_opcode:  don't care
            default: ALU_Control <= ADD_choose;
        endcase

        MemtoReg <= (OPcode == JAL_opcode)?2:((OPcode==L_opcode)?1:0);
        ALU_src_B <= (OPcode==R_opcode || OPcode==B_opcode)?REG_choose:IMM_choose;   
        Jump <= (OPcode==JAL_opcode)?1:0;   
        Branch <= (OPcode == B_opcode)?1:0;     
        RegWrite <= (OPcode == I_opcode || OPcode == R_opcode || OPcode==L_opcode || OPcode==JAL_opcode)?1:0;
        MemRW <= (OPcode == S_opcode)?1:0; 
        CPU_MIO <= 0;    // not use
    end
    
endmodule
```

对我们的设计进行仿真

### 综合设计

有了数据通路和控制单元，我们的工作就已经完成的差不多了。需要把之前的工作组合在一起。我本来使用的Package，但是经常报出文件的警告。所以我直接采用源代码的方式。

```verilog
module IP2CPU(
    input wire clk,rst,
    input wire MIO_ready,
    input wire [31:0] Data_in,
    input wire [31:0] inst_in,

    output wire [31:0] Addr_out,
    output wire [31:0] Data_out,
    output wire [31:0] PC_out,
    output wire MemRW,
    output wire CPU_MIO
    );

    wire ctrl_Jump,ctrl_Branch,ctrl_MemRW,ctrl_RegWrite,ctrl_CPU_MIO,ctrl_ALU_src_B;
    wire [1:0] ctrl_MemtoReg;
    wire [1:0] ctrl_Immsel;
    wire [2:0] ctrl_ALU_Control;
    
    SCPU_ctrl SCPU_ctrl_ins(
        .OPcode(inst_in[6:2]),     //Instruction[6:2]
        .Fun3(inst_in[14:12]),       //Instruction[14:12]
        .Fun7(inst_in[30]),             //Instruction[30]
        .MIO_ready(MIO_ready),
    
        .ImmSel(ctrl_Immsel),
        .ALU_Control(ctrl_ALU_Control),
        .MemtoReg(ctrl_MemtoReg),
        .ALU_src_B(ctrl_ALU_src_B),   
        .Jump(ctrl_Jump),
        .Branch(ctrl_Branch),
        .MemRW(ctrl_MemRW),
        .RegWrite(ctrl_RegWrite),
        .CPU_MIO(ctrl_CPU_MIO)
    );

    DataPath DataPath_ins(
        .ALUSrc_B   (ctrl_ALU_src_B),
        .ALU_Control(ctrl_ALU_Control),
        .Branch     (ctrl_Branch),
        .ImmSel     (ctrl_ImmSel),
        .Jump       (ctrl_Jump),
        .MentoReg   (ctrl_MemtoReg),
        .RegWrite   (ctrl_RegWrite),
        .clk(clk),      .rst(rst),
        .Data_in    (Data_in),
        .inst_field (inst_in),

        .ALU_out(Addr_out),
        .Data_out(Data_out),
        .PC_out(PC_out)
    );
    
    assign MemRW = ctrl_MemRW;
endmodule

```

#### 综合测试

我们上板进行验证，把之前的SOC中的CPU替换成我们的。然后修改I_mem.coe来测试全部的指令：

```
memory_initialization_radix=16;
memory_initialization_vector=
00100513,02000063,00150513,00A54633,
00357693,00356713,00A02023,00002583,
00150513,FE9FF06F;

```

测试的指令为：

```
addi a0,x0,1
beq x0,x0,end
addi a0,a0,1
loop:
	xor a2,a0,a0
    andi a3,a0,0x3
    ori a4,a0,0x3
	sw a0,0(x0)
    lw a1,0(x0)
    addi a0,a0,1
end: j loop
```

### 心得体会

通过这次实验对CPU的运行有了更深的了解。也对Verilog有了进一步的认识，仿真是非常重要的。


另外还有一些踩的坑：

修改I_mem.coe之后，需要重新generate IP才能生效。尽量避免在工程中使用绝对路径。否则Vivado不能帮你管好。Vivado的变量检查有一点弱智，他检查的时候不区分大小写，但是实际上运行的时候是区分的，最好用统一的变量命名法或者借助于别的编辑器自动补全，否则Bug会非常匪夷所思。好吧，我发现他其实是会自动帮你生成变量，大小写不同的就是两个变量了，属实NC。