module-info
===========

使用`module_info.json5`标注模块在SoC中的信息，请参考[pipeLiningAdder](https://github.com/KingFrige/pipeLiningAdder)

#### `module_info.json5`在模块目录中的位置
```
├── flist.f
├── hdl
│   └── pipeLiningAdder.v
├── module.info.json5                      <-- Here
├── README.md
└── sim
    ├── run
    │   ├── dump.vcd
    │   ├── flist.f
    │   ├── run_flist.sh
    │   ├── run.sh
    │   └── test.vpp
    └── testbench
        └── TestBench.v
```

#### `module_info.json5`信息结构
*topModule*
*verdor*
*gateCount_K*
*ramSize_KB*
*slaveSpace_KB*
*protocol*
*flist*
*port*