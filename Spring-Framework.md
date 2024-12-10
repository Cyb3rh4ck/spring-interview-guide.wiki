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

## Loose Coupling: solución con Spring y Alta Cohesión
1. **Utilizar Inyección de Dependencias**: Deja que el contenedor de Spring gestione las instancias de las dependencias.
2. **Declarar interfaces (si es necesario)**: Para que TodoBusinessService dependa de una abstracción y no de una implementación concreta.
3. **Marcar las clases con anotaciones de Spring**: Como @Service y @Repository para que el contenedor las gestione automáticamente.

Aquí está la versión mejorada:

**Interface para el servicio de datos (opcional)**
Esto agrega flexibilidad para cambiar implementaciones si fuera necesario.
````java
public interface TodoDataService {
  List<String> retrieveTodos(String user);
}
````

**Implementación del servicio de datos**
````java
import org.springframework.stereotype.Repository;

@Repository
public class TodoDataServiceImpl implements TodoDataService {
    @Override
    public List<String> retrieveTodos() {
        // Lógica de ejemplo
        return List.of("Tarea 1", "Tarea 2", "Tarea 3");
    }
}
````

**Servicio de negocio**
````java
import org.springframework.stereotype.Service;

@Service
public class TodoBusinessService {

    private final TodoDataService dataService;

    // Constructor para inyección de dependencias
    public TodoBusinessService(TodoDataService dataService) {
        this.dataService = dataService;
    }

    public List<String> getFilteredTodos() {
        // Lógica que utiliza el servicio de datos
        return dataService.retrieveTodos()
                          .stream()
                          .filter(todo -> todo.contains("Importante"))
                          .toList();
    }
}
````

## Configuración en Spring Boot
Spring Boot detectará automáticamente estas clases gracias a las anotaciones @Service y @Repository, y realizará la inyección de dependencias de forma automática. No necesitas configuraciones adicionales si usas escaneos automáticos (@ComponentScan).

## Pruebas unitarias con un Mock
La refactorización también facilita las pruebas unitarias porque puedes usar un mock para el TodoDataService:
````java
import static org.mockito.Mockito.*;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;
import java.util.List;

public class TodoBusinessServiceTest {

    @Test
    public void testGetFilteredTodos() {
        TodoDataService mockDataService = mock(TodoDataService.class);
        when(mockDataService.retrieveTodos()).thenReturn(List.of("Importante - Reunión", "Tarea 2"));

        TodoBusinessService service = new TodoBusinessService(mockDataService);
        List<String> filteredTodos = service.getFilteredTodos();

        assertEquals(1, filteredTodos.size());
        assertTrue(filteredTodos.contains("Importante - Reunión"));
    }
}
````
**Beneficios de esta refactorización**
1. **Alta cohesión**: Cada clase tiene una responsabilidad clara (TodoBusinessService maneja la lógica de negocio, mientras que TodoDataServiceImpl maneja los datos).
2. **Bajo acoplamiento**: Las clases dependen de interfaces o abstracciones.
3. **Facilidad para pruebas**: Es posible usar mocks o stubs para pruebas.
4. **Flexibilidad**: Es más sencillo cambiar o extender la implementación de TodoDataService.

Este enfoque se alinea con los principios SOLID y con las buenas prácticas de diseño en aplicaciones Spring Boot.



