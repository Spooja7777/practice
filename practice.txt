import java.util.*;
class AggressiveCows{
    public static int maxMin(int[] arr, int k) {
     Arrays.sort(arr);
     int low =arr[0],high=arr[arr.length-1]-arr[0],ans=-1;
     while(low<=high){
     int mid=low+((high-low)/2);
     if(canWePlace(arr,mid,k)==true){
         ans = mid;
         low=mid+1;
     }
     else{
        high=mid-1;
     }
     }
     return ans;
    }
    public static boolean canWePlace(int []arr,int distance,int cow){
      int last=arr[0],countCow=1;
      for(int i=1;i<arr.length;i++){
         if(arr[i]-last >= distance){
            countCow++;
            last=arr[i];
         }
         if(countCow==cow){
            return true;
         }
      }
      return false;
    }
 
