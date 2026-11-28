# IMPLEMENTATION-OF-HUFFMAN-CODING
### NAME : PRIYA B
### REG NO : 212224230208
## Aim

To implement the Huffman Coding Algorithm using Python to generate variable-length binary codes for each character based on its frequency of occurrence, thereby achieving efficient data compression.

## Software Used:

Anaconda – Python 3.7

Jupyter Notebook / VS Code

OpenCV (cv2)

NumPy

Matplotlib

## Algorithm

Step 1:Get the input string from the user.

Step 2:Initialize an empty dictionary to store the frequency of each character.

Step 3:Traverse the input string and calculate the frequency of each character.

Step 4:Create tree nodes containing each character and its corresponding frequency.

Step 5:Sort the nodes in ascending order based on their frequencies.

Step 6:Select the two nodes with the smallest frequencies.

Step 7:Combine the selected nodes to create a new node with their total frequency.

Step 8:Repeat steps 6–8 until only one node remains. This forms the Huffman Tree.

Step 9:Traverse the Huffman Tree recursively:

- Assign 0 to the left branch.
- 
- Assign 1 to the right branch.

Step 10:Generate binary Huffman codes for all characters.

Step 11:Display each character along with its corresponding Huffman code.

## Program
```
# Step 1: Get the input string
input_string = "Priya B"  # Example input string

# Step 2: Calculate frequency of each character in the input string
frequency = {}
for char in input_string:
    if char in frequency:
        frequency[char] += 1
    else:
        frequency[char] = 1

# Step 3: Create tree nodes
nodes = [[char, freq] for char, freq in frequency.items()]

# Step 4: Main function to implement Huffman coding
while len(nodes) > 1:
    # Sort nodes based on frequency
    nodes = sorted(nodes, key=lambda x: x[1])

    # Pick two smallest nodes
    left = nodes.pop(0)
    right = nodes.pop(0)

    # Create a new node with combined frequency
    new_node = [[left, right], left[1] + right[1]]
    nodes.append(new_node)

# The final node is the Huffman tree
huffman_tree = nodes[0]

# Step 5: Generate Huffman codes
huffman_codes = {}

def generate_codes(tree, code=""):
    if isinstance(tree[0], str):  # If it's a leaf node
        huffman_codes[tree[0]] = code
    else:  # If it's an internal node, recurse
        generate_codes(tree[0][0], code + "0")
        generate_codes(tree[0][1], code + "1")

generate_codes(huffman_tree)

# Step 6: Print the characters and their Huffman codes
print("Character | Huffman Code")
print("-------------------------")
for char, code in huffman_codes.items():
    print(f"    {char}    |    {code}")
```
## Output

<img width="176" height="143" alt="image" src="https://github.com/user-attachments/assets/c1e7c816-c1a2-44be-94f3-900e07b5c9ef" />

## Result
The Huffman Coding Algorithm was successfully implemented using Python. The character frequencies were calculated, and a Huffman Tree was constructed by repeatedly combining the two nodes with the smallest frequencies. Finally, unique variable-length binary codes were generated for each character based on its frequency.

