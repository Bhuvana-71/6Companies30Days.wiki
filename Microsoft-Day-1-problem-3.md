 Bulls and cows
Solution



class Solution {
    public String getHint(String secret, String guess) {
        

int n=secret.length();
int freq1[]=new int[256];
int freq2[]=new int[256];
Arrays.fill(freq1,0);
Arrays.fill(freq2,0);
int bull=0;
for(int i=0;i<n;i++)
{
   if(secret.charAt(i)==guess.charAt(i))
   {
       bull++;
   }
   else
   {
      freq1[secret.charAt(i)-'0']++;
      freq2[guess.charAt(i)-'0']++;

   }
}
int cow=0;

for(int i=0;i<10;i++)
{
    cow+=Math.min(freq1[i],freq2[i]);
}




return bull+"A"+cow+"B";

    }
}