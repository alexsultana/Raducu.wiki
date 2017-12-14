import java.util.*;

public class Raducu{

  public static void main(String[] args)    
    {

        Scanner sc=new Scanner(System.in);

        int n=sc.nextInt();

        double[] valori=new double[n+1];

        for(int i=0;i<n;i++)
         {
             valori[i]=sc.nextDouble();
            }
            
        double sum1=0;
        int index=-1;
        int lungime1=0;
        int i=0;
        while(i<n)
        {  
            int x=i;
            
            double sum=0;
            int lungime=0;
            if(valori[i]>0)
               {
                 lungime++;
                 sum=sum+valori[i];
                   i++;
                }
            if(valori[i]>0)
            { while(valori[i]>0 && i<n)
               { lungime++;
                 sum=sum+valori[i];
               i++;
            }
           }
           if(valori[i]<=0)
               i++;
           if(lungime>lungime1)
             { lungime1=lungime;
               sum1=sum;
              index=x;
            } 
            if(lungime==lungime1)
               if(sum>sum1)
                 { index=x;
                    }
            
        }
        
        System.out.println(index);
        System.out.println(lungime1);
        
        
    }
}