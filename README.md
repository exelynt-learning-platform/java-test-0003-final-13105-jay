# java-test-0003-final-13105-jay
Final Project Assignment - This repository contains the complete final project code and documentation.

class Main {
    public static void main(String[] args) {
      int irange=5;
      int jrange=5;
      
      for(int i=0;i<irange;i++)
      {
         for(int j=0;j<=i;j++)
          {
             int sum = i+j;
             if(sum%2==0)
             { 
                 System.out.print("1 ");
             }else
             {
                 System.out.print("0 ");
             }
          }
          System.out.println();
      }
     }   
}
