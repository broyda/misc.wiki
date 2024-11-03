# Notes

Spring Web Services using Spring Boot  
-Spring Initializr  
-Spring Devtools (for live reload)  
- Skeleton  
@RestController  
@RequestMapping(method=get, path="/hello")  Better approach is to use @GetMapping, @PostMapping etc  
Configure debug level in application.properties  
Path params. For example, /users/1/todos/300, here 1 and 300 are path variables  
Template for above example would be /users/{name}/todos/{howmany}  

@Pathvariable annotation within the method's argument list  
GET, POST(create), PUT(update), PATCH(update part of a resource), DELETE(Delete a resource)  

It is better to use plurals for ex, /users/1 than /user (fetches all user) or user/1 (fetches first user)  

# DAO layer
@Controller  
