Welcome to the 6Companies30Days wiki!
First  Question solution

class Solution {
    public int evalRPN(String[] tokens) {
        HashSet<String> al=new HashSet<String>();
        al.add("+");
        al.add("-");
        al.add("*");
        al.add("/");




    Stack<String> st=new Stack<String>();
    int ans=0;
    for(int i=0;i<tokens.length;i++)
    {
       if(al.contains(tokens[i]))
       {
          
          if(st.size()>1)
          {
               int second=Integer.parseInt(st.pop());
            
               int first=Integer.parseInt(st.pop());
               

               switch(tokens[i])
               {
                 case "+":
                 ans= first+second;
                 break;

                 case "-":
                 ans= first-second;
                 break;
                 case "*":
                 ans=first* second;
                 break;
                 case "/":
                 ans=first/second;
                 break;
  




               }
               st.push(String.valueOf(ans));
          }
       }

     else 
     {

         st.push(tokens[i]);
     }

    }       

if(!st.isEmpty())
return Integer.parseInt(st.pop());
       
return ans;



    




    }
}
Console







