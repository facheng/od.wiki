**Configuration configuration = new Configuration();**  
// BootstrapServiceRegistry  
// MetadataSources  
// StandardServiceRegistryBuilder  

**configuration.configure("hibernate.cfg.xml");**  
// read the hibernate.cfg.xml as input stream  
// convert the input stream to JaxbCfgHibernateConfiguration  
// LoadedConfig.consume( JaxbCfgHibernateConfiguration jaxbCfg );  

**SessionFactory ourSessionFactory = configuration.buildSessionFactory();**  
// StandardServiceRegistry  
// MetadataBuilder==> Metadata==> SessionFactoryBuilder==> SessionFactory  