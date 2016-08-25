Type1: Write code
Question 1:
Problem 1: An array n - 1 unique numbers in the range from 0 to n - 1. There is only one number in the range from 0 to n - 1 missing. Please write a function to find the missing number. 

Answer: If we scan all numbers in the array, we could get the sum of all numbers. The sum is denoted as sum1. 

Additionally, we could also get the sum of all numbers in the range from 0 to n - 1, which is n*(n-1)/2. The sum is denoted as sum2. 

The only number missing in the array is the difference between sum2 and sum1. 

This solution can be implemented with the following code:

int getOnceNumber_unsorted(int* numbers, int length)
{
    if(numbers == NULL || length <= 0)
        return -1;

    int sum1 = 0;
    for(int i = 0; i < length; ++i)
        sum1 += numbers[i];

    int sum2 = length * (length + 1) / 2;
    return sum2 - sum1;
}

Since we have to scan all numbers in the array, it costs O(n) time if the size of array is n.
Question2: 
Problem 2: An sorted array n - 1 unique numbers in the range from 0 to n - 1. There is only one number in the range from 0 to n - 1 missing. Please write a function to find the missing number. 

Analysis: Of couse, we could use the solution above to solve this problem, which costs O(n) time. This solution does not utilize the properties of sorted arrays. 

Since numbers from 0 to n - 1 are sorted in an array, the first numbers should be same as their indexes. That's to say, the number 0 is located at the cell with index 0, the number 1 is located at the cell with index 1, and so on. If the missing number is denoted as m. Numbers less then m are located at cells with indexes same as values.

The number m + 1 is located at a cell with index m, The number m + 2 is located at a cell with index m + 1, and so on. We can see that, the missing number m is the first cell whose value is not identical to its value.

Therefore, it is required to search in an array to find the first cell whose value is not identical to its value. Since the array is sorted, we could find it in O(lgn) time based on the binary search algorithm as implemented below:

int getOnceNumber_sorted(int* numbers, int length)
{
    if(numbers == NULL || length <= 0)
        return -1;

    int left = 0;
    int right = length - 1;
    while(left <= right)
    {
        int middle = (right + left) >> 1;
        if(numbers[middle] != middle)
        {
            if(middle == 0 || numbers[middle - 1] == middle - 1)
                return middle;
            right = middle - 1;
        }
        else
            left = middle + 1;
    }
   
    if(left == length ) // corrected by Kyunghee Kim
        return length;

    return -1;
}

Type 2: replace code:
Question1 :

public int fibonacci(int n)  {
    if(n == 0)
        return 0;
    else if(n == 1)
      return 1;
   else
      return fibonacci(n - X) + fibonacci(n – X);
}

Answer:
public int fibonacci(int n)  {
    if(n == 0)
        return 0;
    else if(n == 1)
      return 1;
   else
      return fibonacci(n - 1) + fibonacci(n - 2);
}



Question2:  Place the high ,low and middle int variables
int[] data;
int size;

    public boolean binarySearch(int key) 
    {
         int low = 0;
         int high = size - 1;
          
         while(X >= X) {
             int middle = (low + high) / 2;
             if(data[X] == key) {
                 return true;
             }
             if(data[X] < key) {
                 X = middle + 1;
             }
             if(data[X] > key) {
                 X = middle - 1;
             }
        }
        return false;
  }

Answer:
int[] data;
    int size;

    public boolean binarySearch(int key) 
    {
         int low = 0;
         int high = size - 1;
          
         while(high >= low) {
             int middle = (low + high) / 2;
             if(data[middle] == key) {
                 return true;
             }
             if(data[middle] < key) {
                 low = middle + 1;
             }
             if(data[middle] > key) {
                 high = middle - 1;
             }
        }
        return false;
  }




