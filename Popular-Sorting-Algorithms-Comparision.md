* **Algorithm Runtime Comparisions**    

            Algorithm-Type      Algorithm         Random-Case        Worst-Case     
        1.       Sorting      Insertion Sort        O(N*N)             O(N*N)    
        2.       Sorting      Selection Sort        O(N*N)             O(N*N)    
        3.       Sorting      Quick Sort            O(NlogN)           O(N*N)    
        4.       Sorting      Heap Sort             O(NlogN)           O(NlogN)
        5.       Sorting      Merge Sort            O(NlogN)           O(NlogN)
        6.       Sorting      Bubble Sort           O(N*N)             O(N*N)    
        7.       Searching    Linear Search         O(N)               O(N)
        8.       Searching    Binary Search         O(logN)            O(logN)

* **Which sorting algorithm should we use**

        - If the number of items are very small      
                 - Use Selection Sort    
                 - Use Insertion Sort    
                 - (If no, of items is too less ) Bubble Sort   
        - If the items are mostly sorted , use Bubble Sort    
        - If the items do not contain too many duplicates , use Quick Sort 
        - Use Heap Sort otherwise 
        