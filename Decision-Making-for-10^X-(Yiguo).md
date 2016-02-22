Decision Making 
10^x  XOR π^x
1 Selected Function: 10^x  
Reason:  The two functions (10^x  and π^x). Considering 10^x still needing π to finish testing, it is still have π function algorithm in testing in two functions. So I choose  10^x  function.
2 10^x algorithms

There are mainly two algorithms for calculate 10^x , one is Taylor Series, another is Exponential Function.
The two methods shared the same parts:
       ask user to input the number as the exponent;
       if exponent is 1, return 10;
       if exponent is 0, return 1;
       if exponent is bigger than 0 and not equal to 1, will call base 10 power function, return result.
       if exponent is smaller than 0, will transfer exponent= - exponent,  call base 10 power function by exponent , return 1/result.

Taylor Series:
import java.util.Scanner;

public class powCaculatorTaylor {

	public static void main (String[] args){


		System.out.println("please type one number to calculater the power of " + "10^");
		Scanner input = new Scanner (System.in);
		double num = input.nextDouble();
		input.close();

		double result = power10(num);
		System.out.println("10^ " + num + " = "+ result);
		
		System.out.println("Calculating (10^PI and 10^-PI) ...." );
		double resultPi = power10(pinum());		
		System.out.println("By using Pi to test " + "10^PI = " + resultPi);
		System.out.println("By using Pi to test " + "10^-PI = " + 1/resultPi);
	}


	public static double power10(double exponent){

		double sum =1;
		double elem =1;
		double exponentTemp = exponent;
		double numLn10;
		int i=1;

		if (exponent == 0){
			return 1.0;
		}
		
		if (exponent ==1){
			return 10.0;
		}
		
		if (exponent < 0){
			exponentTemp = -exponent;
		}
		
		numLn10= exponentTemp * Math.log(10);
		while(elem>1e-12){
			elem *= numLn10/i;
			sum += elem;
			i++;
		}
		
		if  (exponent < 0){
			sum = 1/sum;
		}
		
		return sum;
	  }   

Exponential Function
public class powCaculatorE {

	public static void main (String[] args){


		System.out.println("please type one number to calculater the power of " + "10^");
		Scanner input = new Scanner (System.in);
		double num = input.nextDouble();
		input.close();

		double result = power10(num);
		System.out.println("10^ " + num + " = "+ result);
		
		System.out.println("Calculating (10^PI and 10^-PI) ...." );
		double resultPi = power10(pinum());		
		System.out.println("By using Pi to test " + "10^PI = " + resultPi);
		System.out.println("By using Pi to test " + "10^-PI = " + 1/resultPi);
	}


	public static double power10(double exponent){
      double result = 1.0;
      int largestNum = 999999999;
     
    
      if (exponent == 0){
		   result = 1.0;
	    }
	    if (exponent ==1){
		   result = 10.0;
	    }else{
	    
       for(int i = 0; i<largestNum; i++){
         // here using Math.log() method temporarily 
     	// considering Dana code log() function
     	// finally will call Dana's log()
         double part = exponent * Math.log(10);
         result *= (1+part/largestNum);
         }
	    }
	    return result;
	 }
}

Share parts: π algorithm and log10(x) algorithm
For 10^x  algorithms, it needs log10(x) algorithm. Fort testing, it needs π algorithm. Considering Dana, another team member will code this function, so it will call log10(x) function from Dana’s code. 
For testing by using π, I just simply use Leibniz formula algorithm by following “pinum” (but for team, Dick will standard π algorithm)for π and another straightly using 3.1415926545880506:

public static double pinum(){
		//LeibnizFormula
		 int count = 999999999;
	      double pi = 0;
	      double denominator = 1;
	 
	      for (int x = 0; x < count; x++) {
	 
	         if (x % 2 == 0) {
	            pi = pi + (1 / denominator);
	         } else {
	            pi = pi - (1 / denominator);
	         }
	         denominator = denominator + 2;
	      }
	        pi = pi * 4;
	        return pi;
	 }

Control algorithm by using Java Math.pow():

public class controlMethod {
	public static void main(String[] args){

	double t1=System.currentTimeMillis();
       
        System.out.println("10^ -3.1415926545880506= " + Math.pow(10.0, -3.1415926545880506));
        System.out.println("10^ -3.1415926545880506= "+Math.pow(10.0, 3.1415926545880506));
        double t2=System.currentTimeMillis();
		System.out.println(t2-t1+ " ms");
		
        double PiNumber = pinum();
        double PiNumber2 = -pinum();
        System.out.println("10^ Pi= "+Math.pow(10.0, PiNumber));
       System.out.println("10^ -Pi= "+Math.pow(10.0, PiNumber2));
        
        double t3=System.currentTimeMillis();
		System.out.println(t3-t1+ " ms");
}
}
3 10^x algorithms selection. 

3.1 Control methods by using  Math.pow():
10^ -3.1415926545880506= 7.217841574156546E-4
10^ -3.1415926545880506= 1385.4557345515816
10^ Pi= 1385.4557345515816
10^ -Pi= 7.217841574156546E-4

3.2 without Pi algorithm

Taylor Series:
Exponent= 3.1415926545880506:
10^ 3.1415926545880506 = 1385.4557345515823
2251.0ms
Exponent= -3.1415926545880506:
10^ -3.1415926545880506 = 7.217841574156541E-4
2973.0 ms
Exponential Function
Exponent= 3.1415926545880506
10^ 3.1415926545880506 = 1385.4557514734279
4797.0 ms
Exponent= -3.1415926545880506
10^ -3.1415926545880506 = 7.217841108300555E-4
5028.0 ms
3.3 with the same Pi algorithm :

Taylor Series:
Exponent=Pi and (-Pi):
By using Pi to test 10^PI = 1385.4557345515823; 7913.0 ms
By using Pi to test 10^-PI = 7.217841574156541E-4; 7866.0 ms
Exponential Function:
Exponent=Pi and (-Pi):
By using Pi to test 10^PI = 1385.4557514734279; 10677.0 ms
By using Pi to test 10^-PI = 7.217841485998403E-4; 10683.0 ms



3.4 result table

	Taylor Series	Exponential Function	Java Math.pow().
Exponent	ms	results	ms	results	ms	results
without Pi 
	exponent =+3.1415926545880506)	2251.0ms	1385.4557345515823	4797.0 ms
	1385.4557514734279
	3ms	1385.4557345515816
	exponent =-3.1415926545880506)	2973.0 ms
	7.217841574156541E-4
	5028.0 ms	7.217841108300555E-4
	4ms	7.217841574156546E-4
With Pi 
	Pi	7913.0 ms	1385.4557345515823	10677.0 ms	1385.4557514734279	7860.0 ms	1385.4557345515816
	-Pi	7866.0 ms	7.217841574156541E-4	10683.0 ms
	7.217841485998403E-4	7867.0 ms
	7.217841574156546E-4

From the result table, by comparing the accuracy and executing time cost, Taylor Series is better than Exponential Function. Even the best statement is using Java Math.pow().
3.4 Instructions on how to run the program
For this individual 10^X, just run and input the number, then get the result. 


