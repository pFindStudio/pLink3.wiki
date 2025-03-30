* [English](#english)
* [中文](#中文)

---

[TOC]

---

# English

## Choosing `MS Data Format`

* **Explanation of `MS Data Format` Options**
   * `RAW (Orbitrap)`:
     * Earlier Thermo Orbitrap instruments
     * Does not support FAIMS
   * `RAW (FAIMS)(Orbitrap New Instrument, Ascend)`:
     * FAIMS-enabled, including newer and earlier Thermo Orbitrap instruments
     * Newer Thermo Orbitrap instruments (e.g., Ascend), including those with or without FAIMS
   * `RAW (Astral)(FAIMS)`:
     * Thermo Astral instruments, with or without FAIMS
   * `d (timsTOF)`:
     * Bruker timsTOF instruments
   * `MGF (Not Recommended)`:
     * [MGF](https://www.matrixscience.com/help/data_file_help.html): A simple text-based spectral peak file
     * [Why MGF is not recommended](#recommendations-for-ms-data-format)
   * `PF2`:
     * Internal binary spectral file used by the pFindStudio series software

* **If encounter any issues, please refer to**: [Spectrum Extraction Fails](https://github.com/pFindStudio/pLink3/wiki/FAQ#failed-spectra-extraction)

### Recommendations for `MS Data Format`

* **Directly loading `RAW` files is recommended**
   * pLink3 uses its internal plugin called `pParse` to extract spectra and convert them to binary `.pf2` files  
   * `pParse` provides precursor mass correction and monoisotopic peak detection functions
   * Additionally, `pParse` supports exporting mixed spectra, meaning that multiple precursors are fragmented in a single MS2
   * The binary `.pf2` format allows for relatively faster read/write operations
   * Similarly, pLink2 also does not recommend `MGF` input and suggests directly loading `RAW` files

* **MGF is not recommended**
   * Although `MGF` is widely used, it is not a standardized format
     * In `MGF` files, spectrum header information requirements vary across software; aside from the minimal definitions, there is no universally accepted standard
   * If the `MGF` file lacks complete information, unexpected bugs might occur during pLink searches
  * **Note**: Under certain settings, `pParse` can also export `.mgf` files, but they are different from those extracted by other tools. The `.mgf` files extracted by third-party tools may lack the additional features provided by `pParse` mentioned above, and thus do not achieve optimal pLink identification performance.

* **If the instrument type lacks native pLink support**
   * For instruments not natively supported by pLink, you may use third-party tools like [MSConvert](https://proteowizard.sourceforge.io/download.html) to export `MGF` as input. (Functional but suboptimal - better than nothing)


---

## Choosing `Multi-process` or `Multi-thread`

* For versions greater than `pLink3.0.16`, a new multi-process mode (`Multi-process`) has been added.

* **Multi-thread mode (`Multi-thread`)**
  * The entire search workflow is handled by only 1 process. On this single process, multiple threads are allocated.
  * `RAW` files are searched sequentially, meaning the next `RAW` file will only be searched after the current one is completed.

* **Multi-process mode (`Multi-process`)**
  * Some parts of pLink only support single-thread operation, such as serial file reading and writing. During these parts, CPU resources cannot be fully utilized, which affects the overall search speed.
  * The motivation behind designing `Multi-process` is to maximize the utilization of CPU resources as configured in the parameters.
  * In `Multi-process` mode, the number of processes and threads per process are automatically allocated by the program, but the total CPU usage will not exceed the configured `CPU Number`.
  * `Multi-process` searches multiple `RAW` files in parallel, merging the results at the end and performing `FDR` quality control together.

### Recommendations for `Multi-process` or `Multi-thread`
* Whether you choose `Multi-process` or `Multi-thread`, it has almost no effect on the identification results. It only relates to the allocation of CPU resources.
* We strongly recommend using `Multi-process` when there are many `RAW` files, as **it will be faster**.
* When there is only one `RAW` file, there is no difference between `Multi-process` and `Multi-thread`.
* If choosing `Multi-process` gets stuck at the following log, and you do not see the process of loading spectra, you can try switching to `Multi-thread` to see if it runs normally.
    ```
    [MultiProcess] Start...
    ```
    * For troubleshooting, please refer to: [Self-Troubleshooting for pLink3 Crashes or Prolonged Runtime](https://github.com/pFindStudio/pLink3/wiki/FAQ#self-troubleshooting-for-plink3-crashes-or-prolonged-runtime)

---

# 中文

## 选择`MS Data Format`
* **`MS Data Format`各项的解释**
   * `RAW (Orbitrap)`:
     * 较早的Thermo的Orbitrap仪器
     * 不支持FAIMS
   * `RAW (FAIMS)(Orbitrap New Instrument, Ascend)`:
     * 使用了FAIMS，包括较早和较新的Orbitrap仪器
     * Thermo较新的Orbitrap仪器，例如Ascend，包括使用或没有使用FAIMS
   * `RAW (Astral)(FAIMS)`:
     * Thermo的Astral仪器，包括使用或没有使用FAIMS
   * `d (timsTOF)`:
     * Bruker的timsTOF仪器
   * `MGF (Not Recommended)`:
     * [MGF](https://www.matrixscience.com/help/data_file_help.html): 简单的存储谱峰的文本文件
     * [为什么不推荐选择MGF](#ms-data-format选择建议)
   * `PF2`:
     * pFindStudio系列软件内部的二进制谱图文件
* **遇到问题请参考**: [若没能成功提取谱图](https://github.com/pFindStudio/pLink3/wiki/FAQ#%E6%B2%A1%E8%83%BD%E6%88%90%E5%8A%9F%E6%8F%90%E5%8F%96%E8%B0%B1%E5%9B%BE)

### `MS Data Format`选择建议
* **推荐直接载入`RAW`文件**
   * pLink3调用内部插件`pParse`提取谱图，并转化为二进制格式的`.pf2`文件   
   * `pParse`有precursor mass校正和monoisotopic peak检测功能
   * 且`pParse`支持混合谱导出，混合谱意为多个precursors共碎裂在一张MS2
   * 二进制格式`pf2`的读写相对更快
   * 同样，pLink2也是不推荐`MGF`输入，建议直接载入`RAW`

* **不推荐选择`MGF`**
   * 虽然`MGF`使用广泛，但`MGF`不是标准格式
     * 不同软件要求的`MGF`的谱图头信息存在差别，除最低定义外，没有公认的规则
   * 若`MGF`所含信息不全，pLink搜索时可能会出现奇怪的bug
   * **注意**：`pParse`部分设置下也导出`.mgf`文件，但和其它工具提取的是不同的。第三方工具提取的`.mgf`可能没有以上说的`pParse`附加的特性，达不到最佳的pLink鉴定性能

* **若有仪器类型pLink没有原生支持**
   * 若某些仪器类型pLink没有原生支持，也可以使用第三方工具导出`MGF`格式作为输入，例如[MSConvert](https://proteowizard.sourceforge.io/download.html)。（仅限跑通pLink软件，有总比没有强）

---

## 选择`Multi-process`或`Multi-thread`

* 大于`pLink3.0.16`的版本，新增多进程模式（`Multi-process`）。

* **多线程模式（`Multi-thread`）**
  * 搜索的全流程，仅1个process在工作。在这1个process的基础上，分配多线程。
  * `RAW`文件是一个接一个顺序搜索，即仅上一个`RAW`搜索完毕，才会进行下一个`RAW`的搜索。

* **多进程模式（`Multi-process`）**
  * pLink的部分环节仅支持单线程工作，例如串行的文件读写。在这些环节时，无法充分利用CPU资源，影响整体的搜索速度。
  * 设计`Multi-process`的动机，即是尽可能充分利用设定的CPU资源。
  * `Multi-process`模式，进程数和每个进程的线程数由程序自动分配，但总的CPU利用数不会超过设定的`CPU Number`。
  * `Multi-process`会并行地同时搜索多个`RAW`，在最后合并结果，并一起进行`FDR`质控。


### `Multi-process`和`Multi-thread`选择建议
* 不管选择`Multi-process`, 还是`Multi-thread`，对鉴定结果几乎没有影响，仅与CPU资源的分配有关系。
* 我们强烈建议在`RAW`文件比较多时，使用`Multi-process`，**速度会更快**。
* 一个`RAW`文件时，`Multi-process`和`Multi-thread`没有区别。
* 如果选择`Multi-process`一直卡在如下日志，没有看到载入谱图的过程，可以尝试切换`Multi-thread`看是否能正常运行
    ```
    [MultiProcess] Start...
    ```
    * 问题排查可参考：[pLink3运行崩溃或时间过长-自我排查](https://github.com/pFindStudio/pLink3/wiki/FAQ#plink3%E8%BF%90%E8%A1%8C%E5%B4%A9%E6%BA%83%E6%88%96%E6%97%B6%E9%97%B4%E8%BF%87%E9%95%BF-%E8%87%AA%E6%88%91%E6%8E%92%E6%9F%A5)



---