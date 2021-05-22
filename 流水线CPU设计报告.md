# 流水线CPU设计

## 一、模块设计

其实流水线有一个好处，就是层次化很清晰（在不考虑冲突的时候），每一个小块的代码比单周期的CPU要简单。整个CPU分成9个模块：
```
U1 : Pipeline_CPU (SCPU_Pipeline.v)
  Write_Back : Pipeline_WB (Pipeline_WB.v)
  MEM_WB : MEM_reg_WB (MEM_reg_WB.v), 
  Memory_Access : Pipeline_MEM (Pipeline_MEM.v), 
  EX_MEM : EX_reg_MEM (EX_reg_MEM.v), 
  Excecute : Pipeline_EX (Pipeline_EX.v), 
  ID_EX : ID_reg_EX (ID_reg_EX.v), 
  Instruction_Decode : Pipeline_ID (Pipeline_ID.v), 
  IF_ID : IF_reg_ID (IF_reg_ID.v), 
  Instruction_Fetch : Pipeline_IF (Pipeline_IF.v)
```
### 1.1 Instruction Fetch

在这个阶段我们要做的事情其实很简单，一个是更新`next PC`，一个是根据`current PC`取指令。由于CPU和存储指令的ROM是分开的，所以我们只需要更新PC就好了，然后把当前的PC传出去给ROM。

```
Pipeline_IF Instruction_Fetch(
        .clk_IF(clk),               //时钟
        .rst_IF(rst),               //复位
        .en_IF(1),                //使能
        .PC_in_IF(PC_out_EXMem),      //取指令PC输入
        .PCSrc(PCSrc_MEM),                //PC输入选择

        .PC_out_IF(PC_out_IF) //PC输出
    );
```

### 1.1.5 IF_ID

其实中间的寄存器保存层的内容大同小异，就是把上一阶段的值保存下来给下一阶段用。唯一需要注意并且很重要的事情是要把哪些数据传下去。

```verilog
IF_reg_ID IF_ID(
    .clk_IFID(clk),
    .rst_IFID(rst),
    .en_IFID(1),
    .PC_in_IFID(PC_out_IF),        //PC输入
    .inst_in_IFID(inst_IF),      	//指令输入

    .PC_out_IFID(PC_out_IFID),  //PC输出
    .inst_out_IFID(inst_out_IFID) //指令输出
);
```

### 1.2 Instruction Decode

在这个阶段要把传入的Instruction进行解码。具体的说，要根据Instrction做三件事：

1. 产生控制信号。
2. 从Register File中相应读取寄存器的值（Register是在CPU中的）。
3. 生成立即数。

然后下面的寄存器的输出是用来debug用的，其实并不需要把所有寄存器的值都输出来。

```verilog
Pipeline_ID Instruction_Decode(
        .clk_ID(clk),
        .rst_ID(rst),
        .Inst_in_ID(inst_out_IFID),
        .RegWrite_in_ID(RegWrite_out_MemWB),
        .Wt_addr_ID(Wt_addr_out_MemWB),
        .Wt_data_ID(Data_out_WB),

        .Wt_addr_out_ID(Wt_addr_out_ID),
        .Rs1_out_ID(Rs1_out_ID),
        .Rs2_out_ID(Rs2_out_ID),
        .Imm_out_ID(Imm_out_ID),
        .ALUSrc_B_ID(ALUSrc_B_ID),
        .ALU_control_ID(ALU_control_ID),
        .Branch_ID(Branch_ID),
        .MemRW_ID(MemRW_ID),
        .Jump_ID(Jump_ID),
        .MemtoReg_ID(MemtoReg_ID),
        .RegWrite_out_ID(RegWrite_out_ID),
        .ra (ra ),
        .sp (sp ),
        .gp (gp ),
        .tp (tp ),
        .t0 (t0 ),
        .t1 (t1 ),
        .t2 (t2 ),
        .s0 (s0 ),
        .s1 (s1 ),
        .a0 (a0 ),
        .a1 (a1 ),
        .a2 (a2 ),
        .a3 (a3 ),
        .a4 (a4 ),
        .a5 (a5 ),
        .a6 (a6 ),
        .a7 (a7 ),
        .s2 (s2 ),
        .s3 (s3 ),
        .s4 (s4 ),
        .s5 (s5 ),
        .s6 (s6 ),
        .s7 (s7 ),
        .s8 (s8 ),
        .s9 (s9 ),
        .s10(s10),
        .s11(s11),
        .t3 (t3 ),
        .t4 (t4 ),
        .t5 (t5 ),
        .t6 (t6 )
        );
```

### 1.2.5 ID_EX

分析一下：

1. 传递PC，因为之后的跳转指令都需要和PC进行计算。
2. 传递寄存器的值。无需多说。
3. 控制信号。

```
    ID_reg_EX ID_EX(
        .clk_IDEX(clk),
        .rst_IDEX(rst),
        .en_IDEX(1),
        
        .PC_in_IDEX(PC_out_IFID),
        .Wt_addr_IDEX(Wt_addr_out_ID),
        .Rs1_in_IDEX(Rs1_out_ID),
        .Rs2_in_IDEX(Rs2_out_ID),
        .Imm_in_IDEX(Imm_out_ID),
        .ALUSrc_B_in_IDEX(ALUSrc_B_ID),
        .ALU_control_in_IDEX(ALU_control_ID),
        .Branch_in_IDEX(Branch_ID),
        .MemRW_in_IDEX(MemRW_ID),
        .Jump_in_IDEX(Jump_ID),
        .MemtoReg_in_IDEX(MemtoReg_ID),
        .RegWrite_in_IDEX(RegWrite_out_ID),

        .PC_out_IDEX(PC_out_IDEX),
        .Wt_addr_out_IDEX(Wt_addr_out_IDEX),
        .Rs1_out_IDEX(Rs1_out_IDEX),
        .Rs2_out_IDEX(Rs2_out_IDEX),
        .Imm_out_IDEX(Imm_out_IDEX),
        .ALUSrc_B_out_IDEX(ALUSrc_B_out_IDEX),
        .ALU_control_out_IDEX(ALU_control_out_IDEX),
        .Branch_out_IDEX(Branch_out_IDEX),
        .MemRW_out_IDEX(MemRW_out_IDEX),
        .Jump_out_IDEX(Jump_out_IDEX),
        .MemtoReg_out_IDEX(MemtoReg_out_IDEX),
        .RegWrite_out_IDEX(RegWrite_out_IDEX)
    );
```

### 1.3 Execute

执行阶段，主要是用加法器计算。要计算的值有三个

1. ALU的运算结果
2. Jal和Branch的跳转PC计算。
3. PC+4的计算。因为Jal指令需要把这个结果写回寄存器。

```verilog
Pipeline_EX Excecute(
        .PC_in_EX(PC_out_IDEX),
        .Rs1_in_EX(Rs1_out_IDEX),
        .Rs2_in_EX(Rs2_out_IDEX),
        .Imm_in_EX(Imm_out_IDEX),
        .ALUSrc_B_in_EX(ALUSrc_B_out_IDEX),
        .ALU_control_in_EX(ALU_control_out_IDEX),

        .PC_out_EX(PC_out_EX),
        .PC4_out_EX(PC4_out_EX),
        .zero_out_EX(zero_out_EX),
        .ALU_out_EX(ALU_out_EX),
        .Rs2_out_EX(Rs2_out_EX)
    );
```

### 1.3.5 EX_MEM

分析一下：

1. PC有关的计算结果之后是要写回PC或者寄存器的。
2. ALU的计算结果和zero。
3. Rs2，这可能是sw的写入的数据。Wt是写回的目标地址。
4. 控制信号

```verilog
EX_reg_MEM EX_MEM(
        .clk_EXMem(clk),
        .rst_EXMem(rst),
        .en_EXMem(1),
    
        .PC_in_EXMem(PC_out_EX),
        .PC4_in_EXMem(PC4_out_EX),
        .Wt_addr_EXMem(Wt_addr_out_IDEX),
        .zero_in_EXMem(zero_out_EX),
        .ALU_in_EXMem(ALU_out_EX),
        .Rs2_in_EXMem(Rs2_out_EX),
        .Branch_in_EXMem(Branch_out_IDEX),
        .MemRW_in_EXMem(MemRW_out_IDEX),
        .Jump_in_EXMem(Jump_out_IDEX),
        .MemtoReg_in_EXMem(MemtoReg_out_IDEX),
        .RegWrite_in_EXMem(RegWrite_out_IDEX),

        .PC_out_EXMem(PC_out_EXMem),
        .PC4_out_EXMem(PC4_out_EXMem),
        .Wt_addr_out_EXMem(Wt_addr_out_EXMem),
        .zero_out_EXMem(zero_out_EXMem),
        .ALU_out_EXMem(ALU_out_EXMem),
        .Rs2_out_EXMem(Rs2_out_EXMem),
        .Branch_out_EXMem(Branch_out_EXMem),
        .MemRW_out_EXMem(MemRW_out_EXMem),
        .Jump_out_EXMem(Jump_out_EXMem),
        .MemtoReg_out_EXMem(MemtoReg_out_EXMem),
        .RegWrite_out_EXMem(RegWrite_out_EXMem)
    );
```

### 1.4 Memory

这个阶段要从Mem中获取内容。但是因为RAM也不再CPU中，所以这个模块要做的工作其实是把要跳转的PC值选出来传回去。很显然，由于控制竞争的原因，这个结果没啥用的。等PC Src传回去了，好几条指令都过去了。我这里多了一个sign的原因是实现了bge和blt指令。

```
    Pipeline_MEM Memory_Access(
        .zero_in_Mem(zero_out_EXMem),
        .sign_in_Mem(ALU_out_EXMem[31]),
        .Branch_in_Mem(Branch_out_EXMem),
        .Jump_in_Mem(Jump_out_EXMem),

        .PCSrc(PCSrc_MEM)
    );
```

### 1.4.5 MEM_WB

这个就是传入可能要写回Regfile的数据了。然后是控制要不要写和写在哪里。

```verilog
    MEM_reg_WB MEM_WB(
        .clk_MemWB(clk),
        .rst_MemWB(rst),
        .en_MemWB(1),
        .PC4_in_MemWB(PC4_out_EXMem),
        .Wt_addr_MemWB(Wt_addr_out_EXMem),
        .ALU_in_MemWB(ALU_out_EXMem),
        .Dmem_data_MemWB(Data_in),
        .MemtoReg_in_MemWB(MemtoReg_out_EXMem),
        .RegWrite_in_MemWB(RegWrite_out_EXMem),

        .PC4_out_MemWB(PC4_out_MemWB),
        .Wt_addr_out_MemWB(Wt_addr_out_MemWB),
        .ALU_out_MemWB(ALU_out_MemWB),
        .DMem_data_out_MemWB(DMem_data_out_MemWB),
        .MemtoReg_out_MemWB(MemtoReg_out_MemWB),
        .RegWrite_out_MemWB(RegWrite_out_MemWB)
    );
```

### 1.5 Write Back

这个模块的工作很简单，就是选择要传回Regfile的数据就好了。

```verilog
    Pipeline_WB Write_Back(
        .PC4_in_WB(PC4_out_MemWB),
        .ALU_in_WB(ALU_out_MemWB),
        .Dmem_data_WB(DMem_data_out_MemWB),
        .MemtoReg_in_WB(MemtoReg_out_MemWB),

        .Data_out_WB(Data_out_WB)
    );
```

## 二、仿真测试

仿真：IF阶段


ID阶段，我们观察寄存器值的变化。由于我没有初始化Distribute memory，所以仿真的值可能和PPT上不同，但是都是正确的。


EX阶段，我们主要观察ALU的结果，可以看到算出的地址、值都是正确的。然后再观察PC值的变化，在0x8c之后跳回了0x00，符合预期。


之后两个模块其实就是上一次实验模块的简单复用，不需要再仿真。

## 三、上板测试

## 四、心得体会

通过实验对流水线和CPU的组成有了更深的了解。