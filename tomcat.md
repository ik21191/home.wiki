Reading **property** file form **conf **folder in **tomcat**:

private static Properties readPropertyFile() throws IOException {<br/>
 File configDir = new File(System.getProperty("catalina.base"), "conf" + File.separator + "ss");  <br/>
 File configFile = new File(configDir, "db.properties");  <br/>
 InputStream stream = new FileInputStream(configFile);<br/>
 Properties properties = new Properties();<br/>
 properties.load(stream);<br/>
 return properties;<br/>
}