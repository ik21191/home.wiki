Reading **property** file form **conf **folder in **tomcat**:
```java
private static Properties readPropertyFile() throws IOException {
 File configDir = new File(System.getProperty("catalina.base"), "conf" + File.separator + "ss");  
 File configFile = new File(configDir, "db.properties");  
 InputStream stream = new FileInputStream(configFile);
 Properties properties = new Properties();
 properties.load(stream);
 return properties;
}
```