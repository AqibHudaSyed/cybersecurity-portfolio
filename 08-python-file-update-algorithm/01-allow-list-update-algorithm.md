# Algorithm for File Updates in Python

I wrote a short Python algorithm that opens an allow list of IP addresses, removes the IPs that should no longer have access, and saves the updated list back to the same file.

## Scenario

I work as a security professional at a health care company. Some employees can reach a restricted subnetwork that holds personal patient records. Access is controlled by an allow list file, `allow_list.txt`, that holds the allowed IP addresses. There is also a `remove_list` of IP addresses whose access must be taken away. My task was to write a Python algorithm that removes those IPs from the allow list and updates the file.

## Skills used

| Area | Used for |
|---|---|
| `with open()` | Opening the file and closing it automatically |
| `.read()` / `.write()` | Reading the file as a string and writing the new contents |
| `.split()` / `.join()` | Turning the string into a list and back into a string |
| `for` loop + `if` | Checking each IP in the remove list |
| `.remove()` | Taking an IP out of the list |

## Full code

```python
import_file = "allow_list.txt"

# IP addresses whose access must be removed (example values)
remove_list = ["192.168.97.225", "192.168.158.170", "192.168.201.40"]

# Read the allow list
with open(import_file, "r") as file:
    ip_addresses = file.read()

# Turn the string into a list of IPs
ip_addresses = ip_addresses.split()

# Remove every IP that is on the remove list
for element in remove_list:
    if element in ip_addresses:
        ip_addresses.remove(element)

# Turn the list back into a string, one IP per line
ip_addresses = "\n".join(ip_addresses)

# Write the updated list back to the file
with open(import_file, "w") as file:
    file.write(ip_addresses)
```

## Example: before and after

These IP addresses are made up, only to show what the code does.

`remove_list = ["192.168.97.225", "192.168.158.170", "192.168.201.40"]`

| `allow_list.txt` before | `allow_list.txt` after |
|---|---|
| 192.168.25.60 | 192.168.25.60 |
| 192.168.97.225 | 192.168.205.12 |
| 192.168.205.12 | 192.168.6.9 |
| 192.168.158.170 | 192.168.52.90 |
| 192.168.6.9 | |
| 192.168.52.90 | |

`192.168.201.40` was on the remove list but not in the allow list, so the `if` check skipped it and nothing broke.

## Step by step

| Step | Code | What it does |
|---|---|---|
| 1. Open | `with open(import_file, "r") as file:` | Opens `allow_list.txt` in read mode. The file closes by itself when the block ends |
| 2. Read | `ip_addresses = file.read()` | Reads the whole file as one string |
| 3. Split | `ip_addresses = ip_addresses.split()` | Breaks the string at spaces and new lines, so each IP becomes a list item |
| 4. Loop + if | `for element in remove_list:` and `if element in ip_addresses:` | Goes through each IP in the remove list and checks if it is in the allow list |
| 5. Remove | `ip_addresses.remove(element)` | Deletes that IP from the list |
| 6. Join | `ip_addresses = "\n".join(ip_addresses)` | Turns the list back into one string, one IP per line |
| 7. Write | `with open(import_file, "w") as file:` and `file.write(ip_addresses)` | Opens the file in write mode and replaces the old contents with the new list |

## Report

### Project description
In this project, I worked on a scenario as a security professional at a health care company responsible for managing employee access to restricted subnetworks containing personal patient records. Access is controlled through an allow list file (`allow_list.txt`) containing authorized IP addresses. My goal was to develop a Python algorithm that automatically checks the allow list against a `remove_list` of employees whose access must be revoked, removes any matching IP addresses, and updates the original file with the revised list.

### Open the file that contains the allow list
To begin, I assigned the string `"allow_list.txt"` to a variable named `import_file`. Then, I used a `with` statement along with the `open()` function to open the file, passing `import_file` as the first argument and `"r"` as the second argument to specify read mode. Using the `with` statement ensures that Python automatically closes the file once the code block finishes executing, and `as file` stores the opened file object in the `file` variable for further processing.

```python
import_file = "allow_list.txt"
with open(import_file, "r") as file:
```

### Read the file contents
Inside the `with` statement, I applied the `.read()` method to the `file` variable to read the entire contents of `allow_list.txt` and convert them into a single string. I stored this output in a new variable named `ip_addresses` so that the data could be parsed and manipulated in the next steps.

```python
    ip_addresses = file.read()
```

### Convert the string into a list
Because the `.read()` method returns the file contents as a single string, individual IP addresses cannot be removed directly. To make the data easier to evaluate and modify, I used the `.split()` method on the `ip_addresses` variable and reassigned the result back to `ip_addresses`. By default, `.split()` divides the string at whitespace characters (such as spaces or new lines) and returns a list of individual IP address strings.

```python
ip_addresses = ip_addresses.split()
```

### Iterate through the remove list
Next, I set up the header of an iterative `for` loop to iterate through `remove_list`, which contains all the IP addresses that need to be revoked. I used `element` as the loop variable and the `in` keyword so that the loop evaluates each IP address in `remove_list` one by one.

```python
for element in remove_list:
```

### Remove IP addresses that are on the remove list
Inside the body of the `for` loop, I wrote an `if` conditional statement using the `in` operator to check whether the current `element` from `remove_list` also exists in the `ip_addresses` list. When the condition evaluates to `True`, I applied the `.remove()` method to `ip_addresses` with `element` as the argument to delete that IP address from the allow list. Applying the `.remove()` method in this way works properly because there are no duplicate IP addresses in the `ip_addresses` list (as `.remove()` only deletes the first matching occurrence it finds).

```python
    if element in ip_addresses:
        ip_addresses.remove(element)
```

### Update the file with the revised list of IP addresses
After removing all unauthorized IP addresses, I converted the `ip_addresses` list back into a single string so it could be written back into the text file. To do this, I applied the `.join()` method to the newline character string `"\n"` and passed `ip_addresses` as the argument, placing each IP address on a new line. Finally, I used a second `with` statement and the `open()` function with `"w"` (write mode) to open `import_file` and overwrite its previous contents using the `.write()` method.

```python
ip_addresses = "\n".join(ip_addresses)
with open(import_file, "w") as file:
    file.write(ip_addresses)
```

### Summary
I developed a Python algorithm to automate updating an IP address allow list (`allow_list.txt`) for a health care organization. The algorithm uses a `with` statement and the `open()` function in read mode (`"r"`), combined with the `.read()` method, to import the file contents as a string, and then converts that string into a list using `.split()`. Next, a `for` loop iterates through `remove_list`, and an `if` statement checks whether each IP address exists in `ip_addresses`, using `.remove()` to delete matching entries. Finally, the revised list is converted back into a newline separated string with `"\n".join()` and written over the original file using a second `with` statement, `open()` in write mode (`"w"`), and the `.write()` method. Automating this process helps maintain accurate access controls and protects sensitive patient records.

## What I learned

- `.read()` gives one long string, so `.split()` is needed before you can remove single items.
- The `if element in ip_addresses` check stops an error when an IP on the remove list is not in the allow list.
- Write mode `"w"` replaces the whole file, so the list must be fully updated before writing.
