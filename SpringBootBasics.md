Welcome to the springboot wiki!
Problems with Spring :

•	Huge framework
•	Multiple setup steps
•	Multiple configuration steps
•	Multiple build and deploy steps

Spring Boot: (makes it easy to create stand alone, production grade spring based applications that you can “just run”.
)

•	Opinionated
•	Convention over configuration
•	Stand alone
•	Production ready

IDE: Spring STS(Spring Tool Suite) 


Contains default Maven configuration: Spring boot starter parent. This tells what versions of the jars (from the dependency) to be downloaded 

All web related jars are downloaded with the help of spring boot starter web

Main class: starting point

With annotation: @SpringBootApplication

SpringApplication.run(source,args)  source: class in which we have main method.

What this statement does is:

•	Setsup default configuration
•	Starts spring application context
•	Performs class path scan
•	Starts Tomcat scan

 


Automatically the return type gets converted to JSON with Spring MVC rest controller.

 


@RestController
public class TopicController {
	
	public List<Topic> getAllTopics(){
		return Arrays.asList(
				new Topic("spring","spring framework","desc"),
				new Topic("hibernate","hibernate framework","desc"),
				new Topic("jbpm","core engine","desc")
				);
	}
}

Lamda expression:

Filtering the list:

private List<Topic> topics = Arrays.asList(
				new Topic("spring","spring framework","desc"),
				new Topic("hibernate","hibernate framework","desc"),
				new Topic("jbpm","core engine","desc")
				);

public Topic getTopic(String id){

	topics.stream().filter(t->t.getId().equals(id)).findFirst().get();

}

 

public void deleteTopic(String id) {
		topics.removeIf(t->t.getId().equals(id));
}


Create application.properties under resources and add key-value pairs to change the values.

Example: server.port=8081


CrudRepository

By extending crudRepository, we get all the crud operations related method readily available.

public interface TopicRepository extends CrudRepository<Topic, String> {

}

Two generic types to be specified for CrudRepository:

1.	Entity Type of the class
2.	Id(primary key) type of the entity


//get all topics

public List<Topic> getAllTopics(){
		//return topics;
		List<Topic> topics=new ArrayList<>();
		topicRepository.findAll()
				.forEach(topics::add);
		return topics;
	}

// get one topic

public Topic getTopic(String id){
		//return topics.stream().filter(t->t.getId().equals(id)).findFirst().get();
		return topicRepository.findOne(id);
	}


topicRepository.save(topic);   save can be used for both adding as well as for updating.

topicRepository.delete(id);


customized methods to filter data (with only declaration in the interface with implementing)


Spring Acutator:

CommandLineRunner and ApplicationRunner

When you want to execute some piece of code exactly before the application startup completes, you can use it then.

public interface CommandLineRunner
Interface used to indicate that a bean should run when it is contained within a SpringApplication. Multiple CommandLineRunner beans can be defined within the same application context and can be ordered using the Ordered interface or @Order annotation.

