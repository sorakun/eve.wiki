### How does exceptions work
Exception will allow the programmer to detect run-time errors, catch them, fix them if possible or simply show errors in a better way.
Every new exception must be inherited from the class `Exception` because it contains errors related method/data. An exception that does is thrown from a non-try block will cause the process to end after printing the error message. So in order to catch them, the programmer will need to use a `try`, `catch` block.

### Creating Exceptions
After creating an exception, it should be thrown just after the error was detected, using `throw` keyword. An exception can be created right in the `throw` statement.

```cpp
import String, Exception;

class TimeFormatException extends Exception
   func TimeFormatException init (String msg)
      super(msg);
   end

   func String getMessage
      return super.getMessage;
   end
end 

class myTime
   func myTime init(int h, int m, int s)
      if h < 0 or h > 23 or m > 59 or m < 0 or s >59 or s < 0 then
         throw new TimeFormatException (new String ("Time Error."));
      end
      self.h = h;
      self.m = m;
      self.s = s;
   end
end
```

### Try/Catch block
Each throw will cause the application to terminate unless it has been called inside a `try` statement and cough with one or many `catch` statement(s).

```cpp
#Example 1

func int main
   Time t = new Time (23, 12, 60);
   # This will cause the application to stop
end

#Example 2

func int main
   Time t;
   try
      t = new Time (23, 12, 60);
   catch TimeFormatException e
      printf("Error, but it's not critical: %s.\n", e.getMessage);
   end
   # Prints an error message, but application continues.
end
```