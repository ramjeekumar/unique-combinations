def combinationSum(candidates, target):
    result = []

    def backtrack(start, current, total):
        # Base case: agar total target ke equal ho gaya
        if total == target:
            result.append(current[:])
            return
        
        # Agar total target se bada ho gaya to stop
        if total > target:
            return
        
        # Loop through candidates
        for i in range(start, len(candidates)):
            # Current element choose karo
            current.append(candidates[i])
            
            # Same element dobara use kar sakte hain
            backtrack(i, current, total + candidates[i])
            
            # Backtrack (last element hata do)
            current.pop()

    backtrack(0, [], 0)
    return result


# Example 1
print(combinationSum([2,3,6,7], 7))

# Example 2
print(combinationSum([2,3,5], 8))

# Example 3
print(combinationSum([2], 1))
