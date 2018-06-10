# Data Type Casting

Changing the data types can increase and decrease the memory bytes occupied. If the memory is decreasing it would require 
explicit casting.

Shown below the memory is increasing left to right.

**byte –> short –> int –> long –> float –> double**

double to any type would require fasting

double j = 0d;
float i = j; // compilation error.

However increasing memory as you probably would know requires no casting.

So 
float j = 0f;
double i = j; // Is completely fine. 

# Java 8 Predicate

Predicates are primarily used for filtering or for testing an object against a parameter. Predicates are a functional interface. They belong the package of Function

    @FunctionalInterface
    public interface<T> Predicate {
    
       public boolean test(T t);
    }

Predicate can use lambda expression.

    Predicate<Integer> greaterThan10 = i -> { return i > 10; };
        Predicate<Integer> smallerThan20 = i -> { return i < 20; };
        
        for (int i = 0; i < 40; i++)
        {
            if(greaterThan10.and(smallerThan20).test(i))
            {
                System.out.println(i);
            }
        }

Code : https://docs.oracle.com/javase/8/docs/api/java/util/function/Predicate.html
	
# Sort  Map by values 

    List<Entry<Character, Integer>> sorted = sortByValue.entrySet().stream()
				 
    .sorted(Map.Entry.comparingByValue(Comparator.reverseOrder())).collect(Collectors.toList());




 