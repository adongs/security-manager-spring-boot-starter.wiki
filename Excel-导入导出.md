### Excel 导入导出



#### Excel导出

> Excel导出是基于esayPoi进行封装的,可以进行简单快速的导出,同时支持excel压缩,方便网络传输


> @ResponseExcel 

|参数名称|类型|说明|默认值
|---|---|---|---|
name|string|导出文件名称,支持El表达式|导出数据
headers|string []|自定义响应header,格式为key:value|空
data|string|数据提取位置,支持El表达式|空
title|strng|表格标题,支持El表达式|空
sheetName|string|导出sheet名称,支持EL表达式|sheet0
excelType|ExcelType|导出版本(HSSF扩展名称.xls 2003版本,XSSF扩展名称.xlsx 2007版本)|ExcelType.XSSF
nameDateTime|string|导出文件名称添加时间|yyyy-MM-dd
nameDateTimePosition|int|时间戳位置(-1在名称前面,0不添加时间戳,1在名称后面)|1
style|IExcelExportStyler|导出风格|ExcelExportStylerDefaultImpl
dataHandler|IExcelDataHandler|自定义数据转换|ExcelDataHandlerDefaultImpl
i18nHandler|IExcelI18nHandler|国际化|DefaultIExcelI18nHandler
compression|boolean|是否压缩|false
compressionFormat|string|压缩格式,可以自己扩展|zip

> 用法

1.如果你不了解[EsayPoi](http://easypoi.mydoc.io)需要提前了解

2.创建实体类(导出模型)

```java
public class TestModel {
    /**
     * 测试字段
     */
    @Excel(name = "测试")
    private String test;
    @Excel(name = "测试2")
    private String sign;

    public String getTest() {
        return test;
    }

    public void setTest(String test) {
        this.test = test;
    }

    public String getSign() {
        return sign;
    }

    public void setSign(String sign) {
        this.sign = sign;
    }
}
```

2.在collection上加上@ResponseExcel注解(支持ResponseEntity)

```java
    //导出方式1
    @GetMapping("t1")
    @ResponseExcel("测试数据")
    public List<TestModel> test2(@RequestParam("count") int count)throws Exception{
        List<TestModel> list = Lists.newArrayList();
        for (int i = 0; i < count; i++) {
            TestModel testModel1 = new TestModel();
            testModel1.setTest(i+"测试");
            testModel1.setSign(i+"测试2");
            list.add(testModel1);
        }
        return list;
    }

    //导出方式2
    @GetMapping("t2")
    @ResponseExcel("测试数据")
    public ResponseEntity test2(@RequestParam("count") int count)throws Exception{
        List<TestModel> list = Lists.newArrayList();
        for (int i = 0; i < count; i++) {
            TestModel testModel1 = new TestModel();
            testModel1.setTest(i+"测试");
            testModel1.setSign(i+"测试2");
            list.add(testModel1);
        }
        return new ResponseEntity(list, HttpStatus.OK);
    }
```

3.自定义响应header,两种方式都支持
```java
    //导出方式1
    @GetMapping("t1")
    @ResponseExcel(name = "测试数据",headers = {"test:test-value"})
    public List<TestModel> test2(@RequestParam("count") int count)throws Exception{
        List<TestModel> list = Lists.newArrayList();
        for (int i = 0; i < count; i++) {
            TestModel testModel1 = new TestModel();
            testModel1.setTest(i+"测试");
            testModel1.setSign(i+"测试2");
            list.add(testModel1);
        }
        return list;
    }

    //导出方式2
    @GetMapping("t2")
    @ResponseExcel("测试数据")
    public ResponseEntity test2(@RequestParam("count") int count)throws Exception{
        List<TestModel> list = Lists.newArrayList();
        for (int i = 0; i < count; i++) {
            TestModel testModel1 = new TestModel();
            testModel1.setTest(i+"测试");
            testModel1.setSign(i+"测试2");
            list.add(testModel1);
        }
        MultiValueMap<String, String> headers = new HttpHeaders();
        headers.add("test","test-value");
        return new ResponseEntity(list,headers, HttpStatus.OK);
    }
```

4.EL表达式提取,新建一个模型包含导出数据,文件名称,标题,和sheet名称
```

/**
 * 导出模型
 * @author yudong
 * @version 1.0
 */
public class Excel {

  /**
     * 导出文件名称
     */
    private String fileName;
    /**
     * excel 标题
     */
    private String title;
    /**
     * sheet名称
     */
    private String sheetName;
    /**
     * 需要导出的数据
     */
    private List<TestModel> data;

    public String getFileName() {
        return fileName;
    }

    public void setFileName(String fileName) {
        this.fileName = fileName;
    }

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public String getSheetName() {
        return sheetName;
    }

    public void setSheetName(String sheetName) {
        this.sheetName = sheetName;
    }

    public List<TestModel> getData() {
        return data;
    }

    public void setData(List<TestModel> data) {
        this.data = data;
    }
}

```

5.EL表达式提取,EL表达式提取模型中的值
```java
    @GetMapping("t1")
    @ResponseExcel(name = "#return.fileName",
            sheetName = "#return.sheetName",
            title = "#return.title",
            data = "#return.data")
    public Excel test0(@RequestParam("count") int count)throws Exception{
        List<TestModel> list = Lists.newArrayList();
        for (int i = 0; i < count; i++) {
            TestModel testModel1 = new TestModel();
            testModel1.setTest(i+"测试");
            testModel1.setSign(i+"测试2");
            list.add(testModel1);
        }
        Excel excel = new Excel();
        excel.setFileName("测试文件名称");
        excel.setSheetName("测试sheet");
        excel.setTitle("标题名称");
        excel.setData(list);
        return excel;
    }


    @GetMapping("t2")
    @ResponseExcel(name = "#return.fileName",
            sheetName = "#return.sheetName",
            title = "#return.title",
            data = "#return.data")
    public ResponseEntity test2(@RequestParam("count") int count)throws Exception{
        List<TestModel> list = Lists.newArrayList();
        for (int i = 0; i < count; i++) {
            TestModel testModel1 = new TestModel();
            testModel1.setTest(i+"测试");
            testModel1.setSign(i+"测试2");
            list.add(testModel1);
        }
        Excel excel = new Excel();
        excel.setFileName("测试文件名称");
        excel.setSheetName("测试sheet");
        excel.setTitle("标题名称");
        excel.setData(list);
        return new ResponseEntity(excel, HttpStatus.OK);
    }
```





5.如果压缩导出excel(默认实现了zip格式压缩,自定义压缩,需要实现Compression接口,并交给spring容器管理,具体可以参考默认ZipCompression)

```java
    @GetMapping("t1")
    @ResponseExcel(name = "测试数据",compression=true)
    public List<TestModel> test2(@RequestParam("count") int count)throws Exception{
        List<TestModel> list = Lists.newArrayList();
        for (int i = 0; i < count; i++) {
            TestModel testModel1 = new TestModel();
            testModel1.setTest(i+"测试");
            testModel1.setSign(i+"测试2");
            list.add(testModel1);
        }
        return list;
    }
```

6.excel样式可以参考ExcelExportStylerDefaultImpl的实现,不需要用spring管理bean

7.excel国际化和数据转换参考DefaultIExcelI18nHandler,ExcelDataHandlerDefaultImpl的实现,需要用spring管理bean


#### Excel导入

> Excel导入是基于esayPoi进行封装的,可以进行快速的导入,同时支持文件保存

> @ResponseExcel 

|参数名称|类型|说明|默认值
|---|---|---|---|
name|string|上传参数名称,如果为空,将上传的所有excel文件导入同一个模型|空
check|boolean|是否开启校验(开启会降低导入速度)|false
group|Class<?> [] |校验组|空
savePath|string|文件保存路径(如果为空则不保存)|空
processor|ExcelProcessor|文件保存处理器,默认实现了同步保存到磁盘,建议自己实现异步保存,提高效率|DefaultFileProcessor

> 用例


1.接收上传文件数据,并保存到指定路径下
```
    @GetMapping(value = "a")
    @ResponseBody
    public String encryption2( @RequestExcel(value = "file",savePath = "/Users/test/Documents/Erdos/demo/target/") List<TestModel> list){
        System.out.println(list.size());
        return "ok";
    }
```

2.自定义文件处理器需要实现ExcelProcessor接口并用spring管理bean
