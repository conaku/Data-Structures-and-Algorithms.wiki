* **Algorithm Runtime Comparisions**    

          Algorithm         Random-Case        Worst-Case     
        1. Insertion Sort        O(N*N)             O(N*N)    
        2. Selection Sort        O(N*N)             O(N*N)    
        3. Quick Sort            O(NlogN)           O(N*N)    
        4. Heap Sort             O(NlogN)           O(NlogN)
        5. Merge Sort            O(NlogN)           O(NlogN)
        6. Bubble Sort           O(N*N)             O(N*N)    

* **Which sorting algorithm should we use**

        - If the number of items are very small      
                 - Use Selection Sort    
                 - Use Insertion Sort    
                 - (If no, of items is too less ) Bubble Sort   
        - If the items are mostly sorted , use Bubble Sort    
        - If the items do not contain too many duplicates , use Quick Sort 
        - Use Heap Sort otherwise 
        