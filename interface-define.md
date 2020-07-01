# gulp flow - interface command

## help

```bash
gulp --helpall
```

## 命令定义

```bash
<> args, must add
[] optional
gulp <v.>:<n.>   [parameter]
gulp <tool>:<v.> [parameter]

work_dir --> work.ts dir

profile --> hook env[tool env]
```

## project

```bash
gulp create:proj -n,--name <name>
gulp clean:proj -n,--name <name>
gulp init:proj -n,--name <name>
```

## verif

### verif help

```bash
gulp verif:help
```

### verif project

- add verif project

```bash
gulp add:verifprj -n <name>
gulp rm:verifprj  -n <name>
```

### verif file

* genarate flist
  - dut flist [sim|syn|dummy]
  - asic flist
  - fpga flist

```bash
gulp vpp:component
gulp _genDutFl [sim|syn|dummy]
gulp gen:dutFl

gulp gen:asicFl  [ -p,--process [--rtl | --pre | --post] ]
gulp gen:fpgaFl  [ -s,--step [sim|syn] ]
```

### scCompile

- build sc testcase
- build sc sim link file

```bash
gulp _compileSCSuitCaseApi
gulp _linkSCSuitCaseApi
gulp build:scSuitcaseApi

gulp build:scSuitSimLib

gulp clean:scsuit
```

### testcase

- add testcase
- build testcase

```bash
gulp _compileSCCase
gulp _linkSCCase

gulp build:sccase [ --case <testcase> -T,-template <template> ]
gulp add:sccase --case <testcase> 

gulp build:cpucase [ --case <testcase> -T,-template <template> ]
gulp add:cpucase --case <testcase> 

gulp build:sdkcase [ --case <testcase> -T,-template <template> ]
gulp add:sdkcase --case <testcase> 
```

### sim[asic & fpga]

- use simulator to sim: vlog/elab/sim

```bash
gulp run:elab [--case <testcase>]
gulp run:sim  [--case <testcase>]

gulp runfpga:elab [ --case <testcase>]
gulp runfpga:sim  [ --case <testcase>]
```

### verdi

- vericom compile rtl
- verdi load flist & fsdb file

```bash
gulp verdi:comp
gulp verdi:load

gulp load:wave
```

### regression

- genarate sim list

```bash
gulp setup:simRegression [-noRun]
gulp setup:rptRegression [-noRun]
```

### report

```bash
gulp show:caserpt [ --case <testcase> ]
```

### doc

```bash
gulp add:casedoc
gulp show:casedoc
```

### clean

```bash
gulp clean:sim
gulp clean:regression
```

## backend

```bash
gulp setup:spglass
gulp setup:lint
gulp setup:fm
gulp setup:pt
gulp setup:syn
gulp setup:pr
```

## fpga

### fpga project

- add fpga project

```bash
gulp add:fpgaprj -n,--name <name>
```

### syn & implemation

```bash
gulp setup:fpga
gulp create:fpgaIP
gulp build:fpga
```

### fpga clean

```bash
gulp clean:fpga
```
