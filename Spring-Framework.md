# What is loose coupling?
## Tight Coupling
````java
public class TodoBusinessService {
  TodoDataServiceImpl dataService = new TodoDataServiceImpl();
````
````java
public class ComplexAlgorithmImpl {
  BubbleSortAlgorithm bubbleSortAlgorithm = new BubbleSortAlgorithm();
````

Se puede observar un problema de acoplamiento fuerte entre `TodoBusinessService` y `TodoDataServiceImpl`, ya que la instancia de TodoDataServiceImpl se crea directamente dentro de la clase TodoBusinessService. Esto viola los principios de Inversión de Dependencias y Inyección de Dependencias (DI), que son fundamentales en Spring para lograr clases más desacopladas y fáciles de probar.

## Solución con Spring y Alta Cohesión
1. **Utilizar Inyección de Dependencias**: Deja que el contenedor de Spring gestione las instancias de las dependencias.
2. **Declarar interfaces (si es necesario)**: Para que TodoBusinessService dependa de una abstracción y no de una implementación concreta.
3. **Marcar las clases con anotaciones de Spring**: Como @Service y @Repository para que el contenedor las gestione automáticamente.

Aquí está la versión mejorada:

## Loose Coupling
````java
@Component
public class TodoBusinessService {
  @Autowired
  TodoDataService dataService;// = new TodoDataService()

  public TodoBusinessService(TodoDataService dataService) {
    this.dataService = dataService;
  }
````
````java
public interface TodoDataService {
  List<String> retrieveTodos(String user);
}
````
