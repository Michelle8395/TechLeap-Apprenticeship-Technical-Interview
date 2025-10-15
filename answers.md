Question 1: Second Largest Number
The most reliable way to find the second-largest number is to first handle duplicates and then sort the list, ensuring we account for edge cases where the list is too short.

Code (Python)
Python

def find_second_largest(numbers):
    # 1. Handle edge case: List must have at least two numbers.
    if len(numbers) < 2:
        return "Error: List must contain at least two numbers."

    # 2. Use a set to easily remove duplicates and convert back to a list
    unique_numbers = sorted(list(set(numbers)))

    # 3. Handle edge case: Not enough unique numbers (e.g., [5, 5, 5])
    if len(unique_numbers) < 2:
        return "Error: Not enough unique numbers to determine a second largest."

    # 4. The second-largest is the second-to-last element in the ascending-sorted list
    # The index is -2 because -1 is the largest.
    return unique_numbers[-2]

# Example usage:
print(find_second_largest([10, 5, 20, 15, 20])) # Output: 15
print(find_second_largest([3, 3, 3]))          # Output: Error: Not enough unique numbers...
print(find_second_largest([5]))              # Output: Error: List must contain at least two numbers.
Explanation of Approach 

My approach prioritizes correctness and handles tricky scenarios like duplicates. I first convert the list to a set to guarantee that all numbers are unique. I then convert the set back to a list and sort it in ascending order. After handling edge cases, the second-largest unique number is simply the item at index -2 (the second-to-last element) of the sorted list.

Question 2: Optimizing a Slow-Loading Page
A slow-loading page is typically a symptom of bottlenecks in three key areas: the network, the server, or the client's browser.

Cause	Problem / Explanation	
Fix / Optimization 

1. Large Media Files	Images and videos that haven't been compressed or correctly sized are usually the single biggest contributors to network load time.	Image Optimization: Use modern formats like WebP or AVIF. Lazy-load any images "below the fold" (not immediately visible). Serve responsive images (using srcset) appropriate for the user's device.
2. Render-Blocking Assets	The browser is forced to pause parsing the HTML document while it downloads and executes JavaScript or loads large CSS files placed in the document head.	Non-Blocking JS/CSS: For JavaScript, use the defer or async attributes on <script> tags. For CSS, inline critical CSS (styles needed for the initial view) and load the rest of the stylesheets asynchronously.
3. Slow Server Response (High TTFB)	The server takes too long to process the request, query the database, and generate the initial HTML payload (Time To First Byte).	Caching & CDN: Implement server-side caching (e.g., Redis, Memcached) to store generated pages or query results. Use a Content Delivery Network (CDN) to distribute and serve static assets closer to the user.


SECTION 2: Web/Software Development (15 marks) 

Question 3: Front-end (User Profile Fetching)
I'll use React because its component-based state management (useState) and side effect handling (useEffect) offer a clean, professional way to manage fetching, loading, and error states.

Code (React/JavaScript)
JavaScript

import React, { useState, useEffect } from 'react';

function UserProfile() {
  // 1. Initialize states for data, loading, and errors [cite: 10]
  const [user, setUser] = useState(null);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState(null);
  const API_URL = 'https://jsonplaceholder.typicode.com/users/1'; // [cite: 7]

  // Use the useEffect hook for data fetching side effects
  useEffect(() => {
    // Set up an async function for cleaner syntax
    const fetchData = async () => {
      try {
        // Fetch the user data [cite: 9]
        const response = await fetch(API_URL);

        // Check for non-network errors (like 404 Not Found)
        if (!response.ok) {
          throw new Error(`HTTP error! Status: ${response.status}`);
        }

        const data = await response.json();
        setUser(data); // Update state with fetched data
      } catch (err) {
        // Handle network or HTTP errors [cite: 10]
        setError(err.message);
      } finally {
        // Always stop loading once the fetch process is complete
        setIsLoading(false); // [cite: 10]
      }
    };
    fetchData();
  }, []); // Empty dependency array means this runs only once after the initial render

  // 2. Handling the loading state [cite: 10]
  if (isLoading) {
    return <p>Loading user data...</p>;
  }

  // 2. Handling the error state [cite: 10]
  if (error) {
    return <p style={{ color: 'red' }}>Error fetching profile: {error}</p>;
  }

  // 1. Displaying the user's name and email [cite: 9]
  return (
    <div>
      <h1>User Profile</h1>
      <p><strong>Name:</strong> {user.name}</p>
      <p><strong>Email:</strong> {user.email}</p>
    </div>
  );
}
Question 4: Back-end / Logic (Total Revenue Calculation)
I'll use JavaScript's Array.prototype.reduce() method, which is the idiomatic way to aggregate a single value (the total revenue) from a list of objects.


Code (JavaScript)
JavaScript

const salesData = [
    {"item": "Pen", "price": 20, "quantity": 3}, // [cite: 14]
    {"item": "Book", "price": 200, "quantity": 2}, // [cite: 15]
    {"item": "Bag", "price": 800, "quantity": 1} // [cite: 16]
];

function calculateTotalRevenue(data) {
    // Use reduce to iterate over the array and accumulate the total sales.
    const total = data.reduce((accumulator, item) => {
        // Revenue for the current item is price * quantity.
        const itemRevenue = item.price * item.quantity;

        // Add this item's revenue to the running total (accumulator).
        return accumulator + itemRevenue;
    }, 0); // Start the accumulator at 0.

    return total;
}

// Example usage: (20*3) + (200*2) + (800*1) = 60 + 400 + 800 = 1260
console.log(calculateTotalRevenue(salesData)); // Output: 1260
SECTION 3: Debugging & Reasoning (10 marks) 

Question 5: Code Debugging (Python List Removal)
The code snippet provided is:

Python

numbers = [1, 2, 3, 4, 5] # 
for i in range(len(numbers)): # [cite: 22]
    if i % 2 == 0: # 
        numbers.remove(i) # 
print(numbers) # [cite: 25]
1. What's wrong with the code? 

There are two main issues:


Modifying while Iterating: The code is trying to remove elements from the numbers list while iterating over it using range(len(numbers)). When an element is removed, the list shrinks, and the indices of all subsequent elements shift. The loop, however, keeps going to the next original index, causing it to skip elements and eventually fail.



Incorrect Removal Method: The command numbers.remove(i) attempts to remove the element whose value is equal to the index i (i.e., 0,1,2,…), not the element at that index.

2. What will it output? 

It will cause a ValueError.

Execution Walkthrough:


i=0: 0 mod 2=0 is true. It executes numbers.remove(0). Since the number 0 is not in the list [1, 2, 3, 4, 5], Python immediately raises a ValueError: list.remove(x): x not in list.



3. How would you fix it to remove even numbers correctly? 

Assuming the intent was to remove elements whose value is even (i.e., remove 2 and 4):

Python

numbers = [1, 2, 3, 4, 5]

# The Fix: Use a list comprehension to create a *new* list, which is the safest way.
# We keep the number (num) if it is NOT even (i.e., it is odd).
fixed_numbers = [num for num in numbers if num % 2 != 0]

print(fixed_numbers) # Output: [1, 3, 5]
This is the "Pythonic" and correct way, as it avoids in-place modification and is much more readable.

SECTION 4: Version Control & Collaboration (5 marks) 

Question 6: Git for Team Collaboration
I would use Git with a Feature Branch Workflow for team collaboration. This approach ensures the main code base (main or develop branch) remains stable while developers work on new features or fixes in isolation.

The Workflow:

Clone: I'd clone the central repository (git clone ...).


Branch: For every task, I'd create a new feature branch (git checkout -b feature/my-new-component).

Develop: I commit small, descriptive changes frequently to my feature branch.

Push & PR: When the feature is complete, I push my branch to the remote (git push origin feature/my-new-component) and open a Pull Request (PR).

Review: I wait for team members to review the code.

Merge: Once approved, the PR is merged into the develop or main branch, ensuring a structured and reviewed path for all code changes.

One common Git command you use often 

git status

Why: This is the most essential command. It gives me an immediate, clear snapshot of the working directory, telling me exactly which files are modified, staged, or untracked. It’s critical for ensuring I commit exactly what I intend to commit.

One problem you’ve faced while using Git and how you solved it 

Problem: Accidentally committing secrets or large files (e.g., a .env file with API keys, or a 50MB log file) to the Git history. Even if you immediately delete the file and commit again, the file still lives in the repository's history, which is a major security risk and bloats the repo size.

Solution: I used the git filter-repo tool (or the older git filter-branch) to completely rewrite the project's history. I ran a command to scan all commits and remove the specific file from every single layer of history. After this, I performed a forced push (git push --force) to overwrite the remote history, effectively making the sensitive file invisible to anyone cloning the repo moving forward.
