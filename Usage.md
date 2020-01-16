
### 1. PDF Generation with InputStream

```

	@Autowired
	private PDFGenerator pdfGenerator;

	String inputFile = classLoader.getResource("csshtml.html").getFile();
	InputStream is = new FileInputStream(inputFile);
	ByteArrayOutputStream bos = (ByteArrayOutputStream) pdfGenerator.generate(is);
	String outputPath = System.getProperty("user.dir");
	String fileSepetator = System.getProperty("file.separator");
	File OutPutPdfFile = new File("csshtml.pdf");
	FileOutputStream op = new FileOutputStream(OutPutPdfFile);
	op.write(bos.toByteArray());
	op.flush();



```

### 2. PDF Generation with Template as String & OutStream


```

	@Autowired
	private PDFGenerator pdfGenerator;

	ClassLoader classLoader = getClass().getClassLoader();
	String inputFileName = classLoader.getResource("test.html").getFile();
	BufferedReader br = new BufferedReader(new FileReader(inputFileName));
	String line;
	StringBuilder sb = new StringBuilder();
	while ((line = br.readLine()) != null) {
		sb.append(line.trim());
	}

	ByteArrayOutputStream bos = (ByteArrayOutputStream) pdfGenerator.generate(sb.toString());
	String outputPath = System.getProperty("user.dir");
	String fileSepetator = System.getProperty("file.separator");
	File OutPutPdfFile = new File("test.pdf");
	FileOutputStream op = new FileOutputStream(OutPutPdfFile);
	op.write(bos.toByteArray());
	op.flush();


```

### 3. PDF Generation with File


```

	@Autowired
	private PDFGenerator pdfGenerator;

	String outputPath = System.getProperty("user.dir");
	String outputFileExtension = ".pdf";
	String fileSepetator = System.getProperty("file.separator");
	ClassLoader classLoader = getClass().getClassLoader();
	String inputFile = classLoader.getResource("textcontant.txt").getFile();
	String generatedPdfFileName = "textcontant";
	pdfGenerator.generate(inputFile, "", generatedPdfFileName);


```


### 4. 