**Problem** an array of numbers given, please find the largest sum of the contiguous subarray. Let the array is `[-2, -3, 4, -1, -2, 1, 5, -3]`, the output is `[4, -1, -2, 1, 5]`, largest sum is 7.

**Answer**
`

public class Maximum_Sum_Contiguous_Subarray {

    private int Solution(int []input) {
        // special case: all numbers are negative
        int max_number = -1 ;
        int []cons = new int[input.length];
        for (int i = 0; i < input.length; i ++) {
            max_number = input[i] > max_number ? input[i]: max_number;
            if (i == 0) {
                cons[0] = input[0] > 0 ? input[0]: 0 ;
            } else {
                cons[i] = cons[i-1] + input[i] > 0 ? cons[i-1] + input[i]: 0 ;
            }
        }
        return max_number > 0?cons[input.length-1]: 1 ;
    }

    public static void main(String args[]) {
        Maximum_Sum_Contiguous_Subarray obj = new Maximum_Sum_Contiguous_Subarray() ;
        //int []input = {-2, -3, 4, -1, -2, 1, 5, -3} ;
        int []input = {-2, -3} ;
        System.out.print(obj.Solution(input)) ;
    }
}
`

**Explanation**

[geeksforgeeks explanation](https://www.geeksforgeeks.org/largest-sum-contiguous-subarray/)