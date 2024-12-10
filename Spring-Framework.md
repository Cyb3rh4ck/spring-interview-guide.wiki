# What is loose coupling?
## Tight Coupling
````java
public class TodoBusinessService {
  TodoDataServiceImpl dataService = new TodoDataServiceImpl();

public class ComplexAlgorithmImpl {
  BubbleSortAlgorithm bubbleSortAlgorithm = new BubbleSortAlgorithm();
````

