Welcome to the timeString wiki!

code:

import java.io.*;
import java.util.*;
import java.text.*;
import java.math.*;
import java.util.regex.*;

public class Solution {

    public static void main(String[] args) {
        Scanner in = new Scanner(System.in);
        int h = in.nextInt();
        int m = in.nextInt();
        
  String []a={"one","two","three","four","five","six","seven","eigth","nine","ten","eleven","twelve","thirteen","fourteen","fiveteen","sixteen","seventeen","eigthteen","nineteen","twenty","twenty one","twenty two","twenty three","twenty four",
            "twenty five" ,"twenty six" ,"twenty seven","twenty eight","twenty nine"};                    
            
       String  hour =new String();
        String  minutes_unit =new String();
        
        for(int i=0;i<12;i++){
           if((h-1)==i){
               if(m>30 && h==12){
                   hour ="one";
               }
               if(m>30){
                   hour=a[i+1];
               }
               else{
                   hour =a[i];
               }
           }
        }
            
        if(m<30){
            if(m==0){
                System.out.print(hour +" o' clock");}
             else if(m==15){
                      System.out.println("quarter past "+hour);
                      
                  }
            else {
                
                    System.out.print(a[m-1]+" minutes past "+hour);
                
            }
        }
            if(m>30){
                  if(m==45){
                      System.out.println("quarter to "+hour);
                      
                  }
                else{
                 m=(60-m)-1;
                    System.out.print(a[m]+" minutes to "+hour);
                
                }
            }
        if(m==30)
            {
            System.out.println("half past "+hour);
        }
        
        
        
        
           
    
}
}
