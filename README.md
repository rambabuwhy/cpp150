# 1. Remove Duplicates from Sorted Array

Given a **sorted integer array `nums`**, remove the duplicates **in-place** such that:

* Each element appears only once
* The relative order is maintained
* Do not use extra space (O(1) extra memory)
* Return the new length of the array

After removing duplicates:

* The first `k` elements of `nums` should contain the unique elements
* It does not matter what remains beyond index `k`

### Example

#### Example 1:

```
Input:  nums = [1,1,2]
Output: 2
Modified nums = [1,2,_]
```

#### Example 2:

```
Input:  nums = [0,0,1,1,1,2,2,3,3,4]
Output: 5
Modified nums = [0,1,2,3,4,_,_,_,_,_]
```

## Code Breakdown

{% code overflow="wrap" %}
```cpp
class Solution {
public:
    int removeDuplicates(vector<int>& nums) {
        
        if(nums.size() < 2) return nums.size();
                
        int i = 1;                     // Slow pointer
        for(int j = 1; j < nums.size(); j++){  // Fast pointer
            
            if(nums[j-1] != nums[j]){   // Found new unique element
                nums[i] = nums[j];      // Place it at slow pointer
                i++;
            }
        }
        return i;
    }
};
```
{% endcode %}

## Why It Works

Because:

* Sorted array guarantees duplicates are adjacent.
* We compare current element with previous.
* Only when different → it's a new unique element.
* We overwrite duplicates safely since:
  * `i <= j` always
  * We only move forward
  *

#### This problem belongs to:

* Two Pointer Pattern
* In-place Array Modification
* Slow-Fast Pointer Technique
* Array Deduplication
* Sliding Window Variant

### Time & Space Complexity

| Complexity | Value |
| ---------- | ----- |
| Time       | O(n)  |
| Space      | O(1)  |

