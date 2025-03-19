* [English](#english)
* [中文](#中文)

---

[TOC]

---

# English

## Choosing `MS Data Format`

* **Explanation of Different `MS Data Format` Options**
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

# 中文

## 选择`MS Data Format`
* **不同`MS Data Format`解释**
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