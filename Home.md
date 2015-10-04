**Different Class for getting input from user are as follows:**
1. BufferedReader class 

2. InputStreamReader class
 
3. DataInputStream class

4. Console class  etc 

**Code of simple Calculator in java:** 

import java.util.Scanner ;

class CalcMethod{

public int s=0;

 CalcMethod(int k){

 s=k;


 }

 void add(int a){

  s=s+a;

output();

  }

 void sub(int a){

  s=s-a;

  output();

  }

 void divid(int a){

  s=s/a;

  output();

  }

 void mult(int a){

  s=s*a;

  output();

  }

 void rem(int a){

  s=s%a;

  output();

  }

 void output(){

 System.out.println("Ans:"+s);

  }

}

 class Calculator{

 public static void main(String arg[]) {

   Scanner obj=new Scanner(System.in);

   int n;

   System.out.println("Enter your number:");

   n=obj.nextInt();

   CalcMethod ob=new CalcMethod(n);

   String ch;

   int no,yn=1;

   while(yn!=0){

   System.out.println("Enter operator:");

   ch=obj.next();

   switch(ch)

   {

    case "+":

    System.out.println("Enter number:");

    no=obj.nextInt();

    ob.add(no);

    break;

    case "-":

    System.out.println("Enter number:");

    no=obj.nextInt();

    ob.sub(no);

    break;

    case "*":

    System.out.println("Enter number:");

    no=obj.nextInt();

    ob.mult(no);

    break;

    case "/":

    System.out.println("Enter number:");

    no=obj.nextInt();

    if(no==0)

    System.out.println("Error");

    else

    ob.divid(no);

    break;

    case "%":

    System.out.println("Enter number:");

    no=obj.nextInt();

    ob.rem(no);

    break;
    
    default:

    System.out.println("Wrong operator try again");

    break;

   }//end of switch statement

   System.out.println("If you want to continue enter 1 else 0");

   yn=obj.nextInt();
   
}//end of while

}//end of main

}//end of Calculator class

.**What is Garbage collector in java ?**
  
Garbage collection is the process of looking at heap memory to know which object is in use or not automatically. garbage collector delets the unused objects from memory.An in use object means that some part of  program still maintains a pointer to that object.  and an unused object means  is no longer referenced by any part of  program. So the memory used by an unreferenced object can be reclaimed.
