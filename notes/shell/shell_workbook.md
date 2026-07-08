## 📋 Shell Workbook



### Level 1 — Navigation



* **Task 1: Print the absolute path of your current directory.**

```bash

pwd



```





* **Task 2: Navigate into geography_game. Verify you're there.**

```bash

cd geography_game && pwd



```





* **Task 3: Navigate into about_the_game. Without using Finder, go back to scrimba_cli_course.**

```bash

cd about_the_game

cd ../.. 

# Or use the absolute path you found: cd /Users/mayukhsaha/Documents/Development/scrimba_cli_course



```





* **Task 4: Go directly to the waters directory from scrimba_cli_course using one command.**

```bash

cd geography_game/cities/waters



```





* **Task 5: Return to your previous directory without typing the whole path.**

```bash

cd -



```







---



### Level 2 — Listing Files



* **Task 6: List every file and directory.**

```bash

ls -Rp



```





* **Task 7: Show hidden files too.**

```bash

ls -la



```





* **Task 8: List everything inside geography_game.**

```bash

ls -Ra geography_game



```





* **Task 9: List everything recursively. Try to visualize the tree.**

```bash

ls -R



```





* **Task 10: Count how many entries exist inside geography_game.**

```bash

find geography_game -type f | wc -l



```







---



### Level 3 — Reading Files



* **Task 11: Print the contents of capitals.txt**

```bash

cat capitals.txt



```





* **Task 12: Open team_members.txt using a pager. Scroll. Quit.**

```bash

less geography_game/about_the_game/team_members.txt

# Press 'q' to exit back to the terminal screen



```





* **Task 13: Show only the first two lines of capitals.txt**

```bash

head -n 2 capitals.txt



```





* **Task 14: Show only the last line.**

```bash

tail -n 1 capitals.txt



```





* **Task 15: Show line numbers while displaying the file.**

```bash

cat -n capitals.txt



```







---



### Level 4 — Finding Things



* **Task 16: Find every file ending in .txt**

```bash

find . -type f -name "*.txt"



```





* **Task 17: Find every Markdown file.**

```bash

find . -type f -name "*.md"



```





* **Task 18: Find every directory.**

```bash

find . -type d



```





* **Task 19: Find every file whose name contains country**

```bash

find . -type f -name "*country*"



```





* **Task 20: How many .txt files are there? Don't count manually.**

```bash

find . -type f -name "*.txt" | wc -l



```







---



### Level 5 — Searching Inside Files



* **Task 21: Search every file for the word Amazon**

```bash

grep -r "Amazon" .



```





* **Task 22: Ignore capitalization while searching.**

```bash

grep -ri "Amazon" .



```





* **Task 23: Show line numbers where the match occurred.**

```bash

grep -rn "Amazon" .



```





* **Task 24: Search recursively through every file.**

```bash

grep -r "Amazon" .



```





* **Task 25: Search recursively for the word river**

```bash

grep -r "river" .



```







---



### Level 6 — Copying and Moving



* **Task 26: Create practice inside scrimba_cli_course**

```bash

mkdir practice



```





* **Task 27: Copy capitals.txt into practice**

```bash

cp capitals.txt practice/



```





* **Task 28: Rename capitals.txt inside practice to world_capitals.txt**

```bash

mv practice/capitals.txt practice/world_capitals.txt



```





* **Task 29: Duplicate the whole forests directory into practice.**

```bash

cp -r geography_game/forests practice/



```





* **Task 30: Move world_capitals.txt back to the parent directory.**

```bash

mv practice/world_capitals.txt .



```







---



### Level 7 — Creating Things



* **Task 31: Create notes.txt**

```bash

touch notes.txt



```





* **Task 32: Create project/scripts/bash using one command.**

```bash

mkdir -p project/scripts/bash



```





* **Task 33: Create three files a.txt b.txt c.txt using one command.**

```bash

touch a.txt b.txt c.txt

# Or your expansion method: touch {a,b,c}.txt



```





* **Task 34: Create logs and inside it today.log**

```bash

mkdir logs && touch logs/today.log



```







---



### Level 8 — Deleting



* **Task 35: Delete notes.txt**

```bash

rm notes.txt



```





* **Task 36: Delete logs**

```bash

rm -r logs



```





* **Task 37: Delete the copied forests directory.**

```bash

rm -r practice/forests



```







---



### Level 9 — Permissions



* **Task 38: View permissions of every file.**

```bash

ls -l



```





* **Task 39: Make rules.txt read-only.**

```bash

chmod 444 rules.txt



```





* **Task 40: Make it writable again.**

```bash

chmod 644 rules.txt



```





* **Task 41: Create hello.sh. Make it executable. Run it.**

```bash

touch hello.sh && chmod +x hello.sh && ./hello.sh



```







---



### Level 10 — Pipes



* **Task 42: Count how many files exist. Use find and a pipe.**

```bash

find . -type f | wc -l



```





* **Task 43: Sort the contents of capitals.txt alphabetically.**

```bash

sort capitals.txt



```





* **Task 44: Count how many lines are inside capitals.txt**

```bash

wc -l capitals.txt



```





* **Task 45: Find every .txt file and sort them alphabetically.**

```bash

find . -type f -name "*.txt" | sort



```







---



### Level 11 — Redirection



* **Task 46: Save the output of ls into files.txt**

```bash

ls > files.txt



```





* **Task 47: Append today's date to files.txt**

```bash

date >> files.txt



```





* **Task 48: Save every .txt filename into text_files.txt**

```bash

find . -type f -name "*.txt" > text_files.txt



```





* **Task 49: Redirect errors into errors.log**

```bash

some_broken_command 2> errors.log



```







---



### Level 12 — Combining Commands



* **Task 50: Find every .txt file. Sort them. Count them. Do everything using one pipeline.**

```bash

find . -type f -name "*.txt" | sort | wc -l



```





* **Task 51: Search recursively for Amazon. Only display filenames.**

```bash

grep -rl "Amazon" .



```





* **Task 52: Display every file larger than zero bytes.**

```bash

find . -type f -size +0c



```





* **Task 53: Print every filename together with its size.**

```bash

find . -type f -exec ls -lh {} +



```







---



### Level 13 — Wildcards



* **Task 54: List every .txt file.**

```bash

ls *.txt



```





* **Task 55: Delete every .log file.**

```bash

rm *.log

# Or cleanly with find safely: find . -type f -name "*.log" -delete



```





* **Task 56: Copy every .txt file into practice.**

```bash

cp *.txt practice/



```





* **Task 57: List every file beginning with large**

```bash

ls large*

# Or recursively: find . -type f -name "large*"



```







---



### Level 14 — Shell Variables



* **Task 58: Store your current directory inside a variable.**

```bash

SCC=$(pwd)



```





* **Task 59: Print that variable.**

```bash

echo $SCC



```





* **Task 60: Use the variable to return to that directory later.**

```bash

cd $SCC



```







---



### Level 15 — Command History



* **Task 61: Show your history.**

```bash

history



```





* **Task 62: Run the previous command again.**

```bash

!!



```





* **Task 63: Search your history for find**

```bash

history | grep "find"



```







---



### Level 16 — Useful One-Liners



* **Task 64: Display every file in the project with absolute paths.**

```bash

find "$(pwd)" -type f



```





* **Task 65: Count every directory.**

```bash

find . -type d | wc -l



```





* **Task 66: Display the ten largest files.**

```bash

du -ah . | sort -rh | head -n 10



```





* **Task 67: Display disk usage of every directory.**

```bash

du -h -d 1 .



```





* **Task 68: Find empty files.**

```bash

find . -type f -empty



```





* **Task 69: Find every executable file.**

```bash

find . -type f -perm +111



```





* **Task 70: Print the entire directory tree.**

```bash

tree .



```







---



### Level 17 — Challenge Problems



* **Challenge 1: Count how many files exist whose names start with large.**

```bash

find . -type f -name "large*" | wc -l



```





* **Challenge 2: Find every .txt file and print only the filename without its path.**

```bash

find . -type f -name "*.txt" -exec basename {} \;



```





* **Challenge 3: Find every directory and count how many files each contains.**

```bash

find . -type d -exec sh -c 'echo -n "{}: "; find "{}" -maxdepth 1 -type f | wc -l' \;



```





* **Challenge 4: Create a backup folder containing the complete project.**

```bash

cp -r ../scrimba_cli_course ../scrimba_cli_course_backup



```





* **Challenge 5: Generate a file called report.txt containing: Today's date, Number of directories, Number of files, Number of .txt files, Total size of the project, List of every file.**

```bash

echo "--- Project Report ---" > report.txt

echo "Date: $(date)" >> report.txt

echo "Directories: $(find . -type d | wc -l)" >> report.txt

echo "Files: $(find . -type f | wc -l)" >> report.txt

echo ".txt Files: $(find . -type f -name "*.txt" | wc -l)" >> report.txt

echo "Total Size: $(du -sh . | awk '{print $1}')" >> report.txt

echo -e "\n--- Complete File List ---" >> report.txt

find . -type f >> report.txt



```