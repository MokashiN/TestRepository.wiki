Creation of Web Based Application
Step1:- Created a Maven Project with the name “TestJava”
 
Errors Faced during creation of index.jsp page
1)	Bootstrap effect was not working 
Solution:- added <c:url value="/resource/bootstrap-3.3.6-dist/css/bootstrap.min.css"/>

2)	Jquery was not working 
Solution :- added <c:url value="/resource/bootstrap-3.3.6-dist/js/jquery-1.12.3.min.js"/>">

3)	Images are not getting displayed in slider and grid 
Solution:-added a path of images folder into it

4)	Bootstrap Grid was not coming as required 
Solution :- refered w3schools.com web site and used the code from that site in my project







Step 2:-
Created a new folder called “com.MyController” and added HelloController.java
 
Errors faced
1)	Request mapping was not happening correctly 
Solution :- added @RequestMapping("/") above the method
Step 3: created a folder called com and added Product.java
 

Step 4: added a “dispatcher-servlet.xml” in “WEB-INF “ folder
 
Errors faced during the phase 
1)	Data source was not created
Solution :- <bean id="myDataSource"
        class="org.springframework.jdbc.datasource.DriverManagerDataSource">
        <property name="driverClassName" value="org.h2.Driver" />
        <property name="url" value="jdbc:h2:tcp://localhost/~/test" />
        <property name="username" value="sa" />
        <property name="password" value="sa" />
    </bean>
2)	Not able to create session factory and not able to create a table
Solution :- added the following code the existing dispatcher-servlet.xml

    <bean id="sessionFactory"
        class="org.springframework.orm.hibernate4.LocalSessionFactoryBean">

        <property name="dataSource" ref="myDataSource" />
        <property name="packagesToScan" value="com.nilesh.model" />

        <property name="hibernateProperties">
            <props>
              <prop key="hibernate.dialect">org.hibernate.dialect.H2Dialect</prop>
                <prop key="hibernate.hbm2ddl.auto">update</prop>
                <prop key="hibernate.show_sql">true</prop>
            </props>
        </property>
    </bean>

Step 6:- created a web.xml file under “WEB-INF” folder
 
Step 7: Created a “resource “folder and added ajs, css, images, js inside it.
 

Step 8:- created all Product, ProductDao , ProductDaoImpl and ProductService, ProductServiceImpl in com folder 
 
Errors faced 
1)	Not able to create SsessionFactoty object
Solution:- @Autowired
    private SessionFactory sessionFactory;
 
    protected Session getSession(){
        return sessionFactory.getCurrentSession();
    }


Step 10:- created ProductDao.java page
 
Errors faced during this page
1)	Not able to Insert the data 
Solution :- Added  public String InsertData()




Step 11:- created ProjectDaoImpl.java
 



Step 12:- created ProductService.java and Product SeriveImpl.java classes
 
ProductServiceImpl.java
 


While clicking on Add Product we faced autowired problem 
Error creating bean with name 'myController': Injection of autowired dependencies failed; nested exception is org.springframework.beans.factory.BeanCreationException: Could not autowire field: private com.ProductService com.MyController.productService; nested exception is org.springframework.beans.factory.CannotLoadBeanClassException: Cannot find class [org.apache.commons.dbcp.BasicDataSource] for bean with name 'dataSource' defined in ServletContext resource [/WEB-INF/dispatcher-servlet.xml]; nested exception is java.lang.ClassNotFoundException: org.apache.commons.dbcp.BasicDataSource

Solution
<tx:annotation-driven />

<context:component-scan base-package="com" />

Add above lines in dispatcher-servlet.xml

Step 13: Added save.jsp file in view folder
 







Step 14: Added AboutUs.jsp file in view folder
 
And done the mapping in the MyCotroller.java file 
		@RequestMapping("/AboutUs")
		public String showAboutUs()
		 {
		System.out.println("in controller");
		return "aboutus";
	}
Step 15: added ViewAll.jsp page in view folder and done mapping
 

Step 16:  added a code in MyController.java file for the add product 
@RequestMapping(value = "/add", method = RequestMethod.GET)  
	 public ModelAndView addProduct(@ModelAttribute("command")ProductBean productBean,  
	   BindingResult result) {  
	  Map<String, Object> model = new HashMap<String, Object>();  
	  model.put("products",  prepareListofBean(productService.listProducts()));  
	  return new ModelAndView("add", model);  
	 }  
	
private List<ProductBean> prepareListofBean(List<Product> products){  
		  List<ProductBean> beans = null;  
		  if(products != null && !products.isEmpty()){  
		   beans = new ArrayList<ProductBean>();  
		   ProductBean bean = null;  
		   for(Product product : products){  
		    bean = new ProductBean();  
		    bean.setId(product.getId());  
		    bean.setName(product.getName());  
		    bean.setPrice(product.getPrice());  
		   
		    beans.add(bean);  
		   }  
		  }  
		  return beans;  
		 }

Step 17 : added a code to display the records
<%@ page language="java" contentType="text/html; charset=ISO-8859-1"  
    pageEncoding="ISO-8859-1"%>  
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>  
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">  
<html>  
<head>  
<title>All Employees</title>  
</head>  
<body>  
<h1>List Mobiles</h1>  
  
  
<c:if test="${!empty prdList}">  
 <table align="left" border="1">  
  <tr>  
   <th>Mobile ID</th>  
   <th>Mobile Name</th>  
   <th>Mobile price</th>  
 
  </tr>  
  
  ${prdList} 
  
  <c:forEach items="${prdList}" var="p">  
   <tr>  
    <td><c:out value="${p.id}"/></td>  
    <td><c:out value="${p.name}"/></td>  
    <td><c:out value="${p.price}"/></td> 
     <td align="center"><a href="<c:url value='/edit?id=${p.id}'/>">Edit</a> | <a href="<c:url value='/delete?id=${p.id}'/>">Delete</a></td> 
   
   </tr>  
  </c:forEach>  
 </table>  
</c:if>  
</body>  
</html>  
And added the following code inside ProductDaoImpl.java file

public List<Product> listProducts() {
		// return (List<MobileProduct>) sessionFactory.getCurrentSession().createCriteria(MobileProduct.class).list(); 
		 System.out.println("in session");
	return	(List<Product>) sessionFactory.openSession().createQuery("from Product").list();
	}


	 public Product getProduct(int id) {
			Session session = this.sessionFactory.openSession();      
	        Product p = (Product) session.load(Product.class, new Integer(id));
	        
	        return p;  
		}

Step 19: added the code to edit the product in mycontroler.java file
@RequestMapping(value = "/edit", method = RequestMethod.GET)  
	 public ModelAndView deleteEmployee(@ModelAttribute("command")ProductBean productBean,  
	    BindingResult result) {  
	   Map<String, Object> model = new HashMap<String, Object>();  
	   model.put("product", prepareProductBean(productService.getProduct(productBean.getId())));  
	   model.put("products",  prepareListofBean(productService.listProducts()));  
	   return new ModelAndView("add", model);  
	  }
	

And created a method inside the ProductDaiImpl.java file
SessionFactory sessionFactory;
	 @Transactional(propagation = Propagation.REQUIRED, readOnly = false) 
	public void addProduct(Product prod) {
		
		sessionFactory.getCurrentSession().saveOrUpdate(prod);
		
		System.out.println("from ProductDaoImpl");
	

	}

Step 20 :- to edit and delete the records I added following line in to the productlist.jsp file
<td align="center"><a href="<c:url value='/edit?id=${p.id}'/>">Edit</a> | <a href="<c:url value='/delete?id=${p.id}'/>">Delete</a></td>

In controller we added the following lines


	 @RequestMapping(value = "/delete", method = RequestMethod.GET)  
	 public ModelAndView editProduct(@ModelAttribute("command")ProductBean productBean,  
	    BindingResult result) {  
	   productService.deleteProduct(prepareModel(productBean));  
	   Map<String, Object> model = new HashMap<String, Object>();  
	   model.put("products", null);  
	   model.put("products",  prepareListofBean(productService.listProducts()));  
	   return new ModelAndView("productlist", model);  
	  }  
	

And inside the  productDAOImpl.java file I have added the following code
public void deleteProduct(Product prod) {
		sessionFactory.openSession().createQuery("DELETE FROM Product WHERE id = "+prod.getId()).executeUpdate();
		

	}



MyController.java

package com;
 
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.validation.BindingResult;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.servlet.ModelAndView;
 
@Controller
public class MyController {
	String message = "Welcome to Spring MVC!";
	
	@Autowired  
	 private ProductService productService;  
 
	@RequestMapping("/")
	public ModelAndView showMessage()
	 {
		System.out.println("in controller");
		ModelAndView mv = new ModelAndView("index");
		return mv;
	}
	
	@RequestMapping("/AboutUs")
	public String showAboutUs()
	 {
		System.out.println("in controller");
		return "aboutus";
	}
	
	@RequestMapping("/ViewAll")
	public String showViewAll()
	 {
		System.out.println("in controller");
		return "viewall";
	}
	

	
	@RequestMapping(value = "/add", method = RequestMethod.GET)  
	 public ModelAndView addProduct(@ModelAttribute("command")ProductBean productBean,  
	   BindingResult result) {  
	  Map<String, Object> model = new HashMap<String, Object>();  
	  model.put("products",  prepareListofBean(productService.listProducts()));  
	  return new ModelAndView("add", model);  
	 }  
	
	@RequestMapping(value = "/save", method = RequestMethod.GET)  
	public ModelAndView saveEmployee(@ModelAttribute("command")ProductBean productBean,   
	   BindingResult result) {  
	Product product = prepareModel(productBean);  
	  productService.addProduct(product);  
	  return new ModelAndView("save");  
	 }  
	
	
	 
	 

	    
	 @RequestMapping(value="/productlist", method = RequestMethod.GET)  
	 public ModelAndView listEmployees( Map<String, Object> model) {  
	  List<Product> lst=productService.listProducts(); 
	  
	  System.out.println(lst);
	  
	  return new ModelAndView("productlist","prdList", lst);  
	 } 
	 
	 @RequestMapping(value = "/delete", method = RequestMethod.GET)  
	 public ModelAndView editProduct(@ModelAttribute("command")ProductBean productBean,  
	    BindingResult result) {  
	   productService.deleteProduct(prepareModel(productBean));  
	   Map<String, Object> model = new HashMap<String, Object>();  
	   model.put("products", null);  
	   model.put("products",  prepareListofBean(productService.listProducts()));  
	   return new ModelAndView("productlist", model);  
	  }  
	
	 
	 @RequestMapping(value = "/edit", method = RequestMethod.GET)  
	 public ModelAndView deleteEmployee(@ModelAttribute("command")ProductBean productBean,  
	    BindingResult result) {  
	   Map<String, Object> model = new HashMap<String, Object>();  
	   model.put("product", prepareProductBean(productService.getProduct(productBean.getId())));  
	   model.put("products",  prepareListofBean(productService.listProducts()));  
	   return new ModelAndView("add", model);  
	  }
	
	 
	
	private Product prepareModel(ProductBean productBean){  
		  Product mobile = new Product();  
		  mobile.setId(productBean.getId());  
		  mobile.setName(productBean.getName());  
		  mobile.setPrice(productBean.getPrice());  
		 
		  productBean.setId(null);  
		  return mobile;  
		 }  
	
	private List<ProductBean> prepareListofBean(List<Product> products){  
		  List<ProductBean> beans = null;  
		  if(products != null && !products.isEmpty()){  
		   beans = new ArrayList<ProductBean>();  
		   ProductBean bean = null;  
		   for(Product product : products){  
		    bean = new ProductBean();  
		    bean.setId(product.getId());  
		    bean.setName(product.getName());  
		    bean.setPrice(product.getPrice());  
		   
		    beans.add(bean);  
		   }  
		  }  
		  return beans;  
		 }
	
	private ProductBean prepareProductBean(Product product){  
		  ProductBean bean = new ProductBean();  
		  bean.setId(product.getId());  
		  bean.setName(product.getName());  
		  bean.setPrice(product.getPrice());  
		 
		  return bean;  
		 } 
}

-------------------------------------------------------------------------------------------------------------------
Product.java

package com;
import javax.persistence.*;

@Entity
@Table
public class Product {

    @Id
    @GeneratedValue
	Integer id;
    @Column
	String name;
    
    @Column
	Integer price;
	
	public Product()
	{
		
	}
	

	public Integer getId() {
		return id;
	}

	public void setId(Integer id) {
		this.id = id;
	}

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}

	public int getPrice() {
		return price;
	}

	public void setPrice(Integer price) {
		this.price = price;
	}
	
	
	

}
ProductBean.java

package com;

public class ProductBean {
Integer id;
String name;
Integer price;
public Integer getId() {
	return id;
}
public void setId(Integer id) {
	this.id = id;
}
public String getName() {
	return name;
}
public void setName(String name) {
	this.name = name;
}
public Integer getPrice() {
	return price;
}
public void setPrice(Integer price) {
	this.price = price;
}
}

ProductDAO.java

package com;

import java.util.*;



	public interface ProductDAO  {  
		   
		 public void addProduct(Product product);  
		  
		 public List<Product> listProducts();  
		   
		 public Product getProduct(int empid);  
		   
		 public void deleteProduct(Product employee);  
		}  
	
	

ProductDAOImpl.java

package com;

import java.util.List;



import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.hibernate.Transaction;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Repository;
import org.springframework.transaction.annotation.Propagation;
import org.springframework.transaction.annotation.Transactional;

@Repository("ProductDAO")
public class ProductDAOImpl implements ProductDAO {
	@Autowired
	
	SessionFactory sessionFactory;
	 @Transactional(propagation = Propagation.REQUIRED, readOnly = false) 
	public void addProduct(Product prod) {
		
		sessionFactory.getCurrentSession().saveOrUpdate(prod);
		
		System.out.println("from ProductDaoImpl");
	

	}
	 @SuppressWarnings("unchecked") 
	public List<Product> listProducts() {
		// return (List<MobileProduct>) sessionFactory.getCurrentSession().createCriteria(MobileProduct.class).list(); 
		 System.out.println("in session");
	return	(List<Product>) sessionFactory.openSession().createQuery("from Product").list();
	}

	 public Product getProduct(int id) {
			Session session = this.sessionFactory.openSession();      
	        Product p = (Product) session.load(Product.class, new Integer(id));
	        
	        return p;  
		}
	public void deleteProduct(Product prod) {
		sessionFactory.openSession().createQuery("DELETE FROM Product WHERE id = "+prod.getId()).executeUpdate();
		

	}

}
ProductService.java

package com;

import java.util.List;

public interface ProductService  {  
	   
	 public void addProduct(Product product);  
	  
	 public List<Product> listProducts();  
	   
	 public Product getProduct(int id);  
	   
	 public void deleteProduct(Product product);  
	} 

	

ProductServiceImpl.java

package com;

import java.util.List;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.transaction.annotation.Propagation;  

@Service("ProductService") 
@Transactional(propagation = Propagation.SUPPORTS, readOnly = true) 

public class ProductServiceImpl implements ProductService {
	
	@Autowired  
	 private ProductDAO productDao;  
	@Transactional(propagation = Propagation.REQUIRED, readOnly = false)  
	public void addProduct(Product product) {
		// TODO Auto-generated method stub
		
		productDao.addProduct(product);

	}
	
	
	public List<Product> listProducts() {
		// TODO Auto-generated method stub
		return productDao.listProducts();
	}

	public Product getProduct(int id) {
		
		 return productDao.getProduct(id);  
		}

	public void deleteProduct(Product mobile) {
		productDao.deleteProduct(mobile);

	}

}
Inside View i.ewebapp/web-inf/view

Aboutus.jsp
<table border=1 height=20% width=30% align=center>
<tr>
<td colspan=2>About Us</td>
</tr>
<tr>
<td>Nilesh Mokashi<br>
	Kalyan, Mumbai<br>
	Email :- nilesh.mokashi@gmail.com</td>
</table>
----------------------------------------------------------------------------------

Add.jsp
<%@ page language="java" contentType="text/html; charset=ISO-8859-1"  
    pageEncoding="ISO-8859-1"%>  
<%@taglib uri="http://www.springframework.org/tags/form" prefix="form"%>  
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>  
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">  
<html>  
 <head>  
  <meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">  
  <title>Spring MVC Form Handling</title>  
 </head>  
 <body>  
  <h2>Add Employee Data</h2>  
  <form:form method="GET" action="save">  
      <table>  
       <tr>  
           <td><form:label path="id">product No:</form:label></td>  
           <td><form:input path="id" value="${mobile.id}"/></td>  
       </tr>  
       <tr>  
           <td><form:label path="name">product Name:</form:label></td>  
           <td><form:input path="name" value="${mobile.name}"/></td>  
       </tr>  
       <tr>  
           <td><form:label path="price">product price:</form:label></td>  
           <td><form:input path="price" value="${mobile.price}"/></td>  
       </tr>  
       
          <tr>  
         <td colspan="2"><input type="submit" value="Submit"/></td>  
        </tr>  
   </table>   
  </form:form>  

Productlist.jsp
<%@ page language="java" contentType="text/html; charset=ISO-8859-1"  
    pageEncoding="ISO-8859-1"%>  
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>  
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">  
<html>  
<head>  
<title>All Employees</title>  
</head>  
<body>  
<h1>List Mobiles</h1>  
  
  
<c:if test="${!empty prdList}">  
 <table align="left" border="1">  
  <tr>  
   <th>Mobile ID</th>  
   <th>Mobile Name</th>  
   <th>Mobile price</th>  
 
  </tr>  
  
  ${prdList} 
  
  <c:forEach items="${prdList}" var="p">  
   <tr>  
    <td><c:out value="${p.id}"/></td>  
    <td><c:out value="${p.name}"/></td>  
    <td><c:out value="${p.price}"/></td> 
     <td align="center"><a href="<c:url value='/edit?id=${p.id}'/>">Edit</a> | <a href="<c:url value='/delete?id=${p.id}'/>">Delete</a></td> 
   
   </tr>  
  </c:forEach>  
 </table>  
</c:if>  
</body>  
</html>  
Save.jsp
<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
    pageEncoding="ISO-8859-1"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>Insert title here</title>
</head>
<body>
successfully saved...........
</body>
</html>
Viewall.jsp
<h4> View All </h4>

Dispatcher-servlet.xml
<?xml version="1.0" encoding="UTF-8"?><beans xmlns="http://www.springframework.org/schema/beans"
xmlns:context="http://www.springframework.org/schema/context"
xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
xmlns:mvc="http://www.springframework.org/schema/mvc"
xmlns:tx="http://www.springframework.org/schema/tx"
xsi:schemaLocation="
http://www.springframework.org/schema/mvc
http://www.springframework.org/schema/mvc/spring-mvc-4.0.xsd
http://www.springframework.org/schema/beans
http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
http://www.springframework.org/schema/context
http://www.springframework.org/schema/context/spring-context-3.0.xsd
http://www.springframework.org/schema/beans 
  http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
  http://www.springframework.org/schema/aop 
  http://www.springframework.org/schema/aop/spring-aop-2.5.xsd
  http://www.springframework.org/schema/context 
  http://www.springframework.org/schema/context/spring-context-2.5.xsd
  http://www.springframework.org/schema/tx 
  http://www.springframework.org/schema/tx/spring-tx-3.0.xsd">
 
<tx:annotation-driven />

<context:component-scan base-package="com" />
 
<bean
class="org.springframework.web.servlet.view.InternalResourceViewResolver">
<property name="prefix">
<value>/WEB-INF/view/</value>
</property>
<property name="suffix">
<value>.jsp</value>
</property>
</bean>

<mvc:resources mapping="/resource/**" location="/resource/" />
<mvc:annotation-driven />

<bean id="dataSource" class="org.apache.commons.dbcp.BasicDataSource"
        destroy-method="close">
        <property name="driverClassName" value="org.h2.Driver" />
        <property name="url"
            value="jdbc:h2:tcp://localhost/~/test" />
        <property name="username" value="sa" />
        <property name="password" value="sa" />
    </bean>
    
    <bean id="sessionFactory"
        class="org.springframework.orm.hibernate4.LocalSessionFactoryBean">
        <property name="dataSource" ref="dataSource" />
        <property name="packagesToScan" value="com"/>
        <property name="annotatedClasses">
            <list>
                <value>com.Product</value>
            </list>
        </property>
            
        <property name="hibernateProperties">
        
        
            <props>
                <prop key="hibernate.dialect">org.hibernate.dialect.H2Dialect
                </prop>
                
                <prop key="hibernate.hbm2ddl.auto">update</prop>
                <prop key="hibernate.show_sql">true</prop>
         </props>
        </property>
        </bean>
     <bean id="transactionManager"
        class="org.springframework.orm.hibernate4.HibernateTransactionManager">
        <property name="dataSource" ref="dataSource" />
        <property name="sessionFactory" ref="sessionFactory" />
    </bean>  
</beans>
Web.xml

<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://java.sun.com/xml/ns/javaee" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd" id="WebApp_ID" version="3.0">
  <display-name>Archetype Created Web Application</display-name>
  <servlet>
		<servlet-name>dispatcher</servlet-name>
		<servlet-class>
			org.springframework.web.servlet.DispatcherServlet
		</servlet-class>
		<load-on-startup>1</load-on-startup>
	</servlet>
	
	<servlet-mapping>
		<servlet-name>dispatcher</servlet-name>
		<url-pattern>/</url-pattern>
	</servlet-mapping>
 
	<context-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>/WEB-INF/dispatcher-servlet.xml</param-value>
	</context-param>
	<listener>
		<listener-class>
			org.springframework.web.context.ContextLoaderListener
		</listener-class>
	</listener>
</web-app>

Index.jsp
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Bootstrap Case</title>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
  <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/css/bootstrap.min.css">
  <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.2/jquery.min.js"></script>
  <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.6/js/bootstrap.min.js"></script>
   <style>
 
    .navbar {
      margin-bottom: 0;
      border-radius: 0;
    }
    

    footer {
      background-color: #f2f2f2;
      padding: 25px;
    }
    
  .carousel-inner img {
      width: 50%; /* Set width to 100% */
      margin: auto;
      min-height:30px;
  }

  /* Hide the carousel text when the screen is less than 600 pixels wide */
  @media (max-width: 600px) {
    .carousel-caption {
      display: none; 
    }
  }
  </style>
</head>
<body>

<nav class="navbar navbar-default">
  <div class="container-fluid">
    <div class="navbar-header">
      <a class="navbar-brand" href="#">WebSiteName</a>
    </div>
    <ul class="nav navbar-nav">
      <li class="active"><a href="#">Home</a></li>
      <li><a href="AboutUs">About Us</a></li>
      <li><a href="ViewAll">View All</a></li>
      <li><a href="Register">Register</a></li>
      <li><a href="Admin">Admin</a></li>
         <li><a href="<c:url value='/add'/>">Add Products</a></li>
    <li><a href="<c:url value='/productlist'/>">Display products</a></li>
    </ul>
  </div>
</nav>
  
<div class="container">
  <h3>Basic Navbar Example</h3>
  <p>A navigation bar is a navigation header that is placed at the top of the page.</p>
</div>
<div id="myCarousel" class="carousel slide" data-ride="carousel">
  <!-- Indicators -->
  <ol class="carousel-indicators">
    <li data-target="#myCarousel" data-slide-to="0" class="active"></li>
    <li data-target="#myCarousel" data-slide-to="1"></li>
    <li data-target="#myCarousel" data-slide-to="2"></li>
  </ol>

  <!-- Wrapper for slides -->
  <div class="carousel-inner" role="listbox">
    <div class="item active">
      <img src="resource/images/download.jpg" alt="Chania" align=center>
    </div>

    <div class="item">
      <img src="resource/images/download1.jpg" alt="India" align=center>
    </div>

    <div class="item">
      <img src="resource/images/download2.jpg" alt="Flower" align=center>
    </div>
    <div class="container">
        
</div>
<div class="container">
   
</div>

  <!-- Left and right controls -->
  <a class="left carousel-control" href="#myCarousel" role="button" data-slide="prev">
    <span class="glyphicon glyphicon-chevron-left" aria-hidden="true"></span>
    <span class="sr-only">Previous</span>
  </a>
  <a class="right carousel-control" href="#myCarousel" role="button" data-slide="next">
    <span class="glyphicon glyphicon-chevron-right" aria-hidden="true"></span>
    <span class="sr-only">Next</span>
  </a>
</div>
<div class="row">
<div class="col-md-3 col-sm-4 col-xs-6"><a href="category4?no=1"><img src="resource/images/download.jpg"/>  </a></div>
 <div class="col-md-3 col-sm-4 col-xs-6"> <a href="category4?no=2"><img src="resource/images/download1.jpg"/></a></div>
 <div class="col-md-3 col-sm-4 col-xs-6""> <a href="category4?no=3"><img src="resource/images/download2.jpg"/></a></div>
 </div>
</body>
</html>


