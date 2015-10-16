# Mutable and immutable objects in java.
Mutable objects have fields that can be changed. 
# Immutable objects
immutable object is an object whose state cannot be modified after it is created.Immutable have no fields that can be changed after the project is created. A very simple example of immutable object is a object without any field. for example a simple comparator implementation.

In Java, objects are referred by references. If an object is known to be immutable, the object reference can be shared. For example, Boolean, Byte, Character, Double, Float, Integer, Long, Short, and String are immutable classes in Java, but the class StringBuffer is a mutable object in addition to the immutable String.

class Program {

  public static void main(String[] args) {

    String str = "HELLO";

    System.out.println(str);

    str.toLower();

    System.out.println(str);

  }

}

# The output result is:

HELLO

HELLO

The str1 references a new String object that contains "hello". The String object's method never affects the data the String object contains, excluding the constructor.

