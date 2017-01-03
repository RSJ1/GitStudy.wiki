import java.util.Scanner;

public class 문제5_2 {

	public static void main(String[] args) {
	      // TODO Auto-generated method stub
	      Scanner scan = new Scanner(System.in);
	      int total=0;
	      String[] day = {"일","월","화","수","목","금","토"};
	     
	      
	      System.out.print("년도 입력 : ");
	      int year = scan.nextInt();
	      
	      System.out.print("월 입력 : ");
	      int month = scan.nextInt();
	      
	      System.out.println(year+"년도 "+month+"월");
	      
	      for(int i=0;i<day.length;i++){
	         System.out.printf("%s\t",day[i]);
	      }
	  
	   
	    	  
	      total = total + (year-1)*365 + (year-1)/4 - (year-1)/100 + (year-1)/400; // 전년도까지
	      System.out.println(total);
	      
	      
	      int feu;
	      if(year%4 ==0 && year%100 !=0 || year%400==0){
    		  feu=29; 
    	  }else feu=28;
	      
	      
	      int[] month_day = {0,31,feu,31,30,31,30,31,31,30,31,30,31};
	      
	      for(int i=1;i<month;i++){
	    	  
	    	 total = total + month_day[i];
	      }//전달까지
	      
	      total = total +1 ;
	      
	      int week = total%6;
	      System.out.println(week+" "+total);
	      System.out.println();
	      
	      for(int i=0;i<week;i++){
	    	  System.out.printf("\t");
	      }
	      int b = 0;
	      if(month==1 || month==3 || month==5 || month==7 || month==8 || month==10 || month==12) // 전달까지 윤달 합쳐서
		      b= 31;
		      else if(month ==2){
		    	  if(year%4 ==0 && year%100 !=0 || year%400==0){
		    		  b=29; 
		    	  }else b=28; 
		      }else
		    	  b = 30;	
	      
	      for(int i=1;i<=b;i++){
	    	  System.out.printf("%2d\t",i);
	    	  if((total+i)%7==6){
	    		  System.out.println();
	    	  }
	      }	

	      
	}
}