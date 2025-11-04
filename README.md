# Shell Practicals — Fixed Scripts & README

This document contains corrected, robust, and commented shell scripts for Practicals 5–9 from your submission, plus usage instructions. Save each code block into the filename shown above the block (or copy as you like), make the file executable (`chmod +x filename.sh`) and run with `./filename.sh` or `sh filename.sh` depending on your environment.

---

## Safety & conventions used in scripts

* All scripts use `#!/usr/bin/env bash`.
* Many scripts enable safe flags: `set -euo pipefail` where appropriate and perform argument validation.
* For floating-point arithmetic we use `bc -l` and ensure sensible scaling.
* Input is read with `read -r` to avoid surprises with backslashes.
* Data files use `|` as a delimiter and include a header row. Scripts create the DB file if it does not exist.

---

## Practical 5 — Basic arithmetic and small utilities

### 1. `practical5_sum_product_avg.sh`

Save as `practical5_sum_product_avg.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "Enter four integers separated by spaces:"
read -r a b c d
# Validate inputs are integers
for v in "$a" "$b" "$c" "$d"; do
  if ! [[ "$v" =~ ^-?[0-9]+$ ]]; then
    echo "Error: '$v' is not an integer." >&2
    exit 1
  fi
done

sum=$((a + b + c + d))
product=$((a * b * c * d))
# Average with 3 decimal places using bc
avg=$(printf "%s\n" "$sum / 4" | bc -l)
# Format avg to 3 decimal places
avg_fmt=$(printf "%.3f" "$avg")

echo "Sum = $sum"
echo "Average = $avg_fmt"
echo "Product = $product"
```

### 2. `practical5_calculator.sh` — menu-driven calculator

Save as `practical5_calculator.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

while true; do
  clear
  cat <<'MENU'
Simple Calculator
1) Addition
2) Subtraction
3) Multiplication
4) Division
5) Exit
MENU

  read -rp "Enter your choice [1-5]: " choice
  case "$choice" in
    1|2|3|4)
      read -rp "Enter first number: " x
      read -rp "Enter second number: " y
      # Use bc for general math (supports float)
      case "$choice" in
        1) echo "$x + $y = " $(echo "$x + $y" | bc -l) ;;
        2) echo "$x - $y = " $(echo "$x - $y" | bc -l) ;;
        3) echo "$x * $y = " $(echo "$x * $y" | bc -l) ;;
        4)
          if [[ $(echo "$y == 0" | bc -l) -eq 1 ]]; then
            echo "Error: Division by zero.";
          else
            echo "$x / $y = " $(echo "scale=6; $x / $y" | bc -l)
          fi ;;
      esac
      read -rp "Press Enter to continue..." _ ;;
    5) echo "Bye."; exit 0 ;;
    *) echo "Invalid option."; read -rp "Press Enter..." _ ;;
  esac
done
```

### 3. `practical5_gross_salary.sh`

Save as `practical5_gross_salary.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

read -rp "Enter Basic salary: " basic
if ! [[ "$basic" =~ ^[0-9]+(\.[0-9]+)?$ ]]; then
  echo "Error: invalid salary." >&2
  exit 1
fi

# Percentages
da=$(echo "scale=2; $basic * 10 / 100" | bc -l)
hra=$(echo "scale=2; $basic * 20 / 100" | bc -l)
# gross
gross=$(echo "scale=2; $basic + $da + $hra" | bc -l)

echo "DA = $da"
echo "HRA = $hra"
echo "Gross salary = $gross"
```

### 4. `practical5_factorial.sh`

Save as `practical5_factorial.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

read -rp "Enter a non-negative integer to compute factorial: " n
if ! [[ "$n" =~ ^[0-9]+$ ]]; then
  echo "Error: please enter a non-negative integer." >&2
  exit 1
fi

result=1
for ((i=2;i<=n;i++)); do
  result=$((result * i))
done

echo "Factorial of $n is $result"
```

### 5. `practical5_max_min.sh` — max & min from command-line

Save as `practical5_max_min.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

if [ "$#" -lt 1 ]; then
  echo "Usage: $0 num1 [num2 ...]" >&2
  exit 1
fi

max=$1
min=$1
for v in "$@"; do
  if ! [[ "$v" =~ ^-?[0-9]+$ ]]; then
    echo "Error: '$v' not an integer." >&2; exit 1
  fi
  (( v > max )) && max=$v
  (( v < min )) && min=$v
done

echo "Largest of $* is $max"
echo "Smallest of $* is $min"
```

---

## Practical 6 — Loops

### 1. `practical6_series_sum.sh` — sum 1 + x + x^2 + x^3 + x^4

Save as `practical6_series_sum.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

read -rp "Enter value of x (number): " x
# compute using bc
sum=0
for i in {0..4}; do
  term=$(echo "scale=6; $x ^ $i" | bc -l)
  sum=$(echo "scale=6; $sum + $term" | bc -l)
done

printf "Sum = %.6f\n" "$sum"
```

### 2. `practical6_sum_args.sh` — sum of command-line args

Save as `practical6_sum_args.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

if [ "$#" -eq 0 ]; then
  echo "Usage: $0 num1 num2 ..." >&2
  exit 1
fi
sum=0
for v in "$@"; do
  if ! [[ "$v" =~ ^-?[0-9]+$ ]]; then
    echo "Error: '$v' not an integer." >&2; exit 1
  fi
  sum=$((sum + v))
done

echo "Summation of $# numbers is: $sum"
```

### 3. `practical6_reverse_string.sh`

Save as `practical6_reverse_string.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

read -r -p "Enter string: " string
# Use rev if available, fallback to bash loop
if command -v rev >/dev/null 2>&1; then
  echo "$(echo "$string" | rev)"
else
  len=${#string}
  revstr=""
  for ((i=len-1;i>=0;i--)); do
    revstr+="${string:i:1}"
  done
  echo "$revstr"
fi
```

### 4. `practical6_sum_digits.sh`

Save as `practical6_sum_digits.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

read -rp "Enter a non-negative integer: " n
if ! [[ "$n" =~ ^[0-9]+$ ]]; then
  echo "Error: enter a non-negative integer." >&2; exit 1
fi
sum=0
orig=$n
while [ "$n" -gt 0 ]; do
  digit=$((n % 10))
  sum=$((sum + digit))
  n=$((n / 10))
done

echo "Sum of digits of $orig is $sum"
```

### 5. `practical6_string_ops.sh`

Save as `practical6_string_ops.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail

read -rp "Enter the string: " s
read -rp "Enter substring start index (0-based): " start
read -rp "Enter substring length: " length
read -rp "Enter a character to find: " ch

# length
echo "Length: ${#s}"
# substring
substr=${s:start:length}
echo "Substring: '$substr'"
# location (1-based) using expr index; 0 if not found
pos=$(expr index "$s" "$ch")
if [ "$pos" -eq 0 ]; then
  echo "Character '$ch' not found"
else
  echo "Character '$ch' first occurs at position $pos (1-based)"
fi
```

---

## Practical 7 — Control structures

### 1. `practical7_palindrome.sh`

Save as `practical7_palindrome.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
read -rp "Enter string: " s
rev=$(echo "$s" | rev)
if [[ "$s" == "$rev" ]]; then
  echo "'$s' is a palindrome."
else
  echo "'$s' is not a palindrome."
fi
```

### 2. `practical7_prime.sh`

Save as `practical7_prime.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
read -rp "Enter an integer: " n
if ! [[ "$n" =~ ^-?[0-9]+$ ]]; then
  echo "Error: integer required." >&2; exit 1
fi
if [ "$n" -lt 2 ]; then
  echo "$n is not a prime number."
  exit 0
fi
for ((i=2;i*i<=n;i++)); do
  if [ $((n % i)) -eq 0 ]; then
    echo "$n is not a prime number (divisible by $i)."
    exit 0
  fi
done

echo "$n is a prime number."
```

### 3. `practical7_char_type.sh`

Save as `practical7_char_type.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
read -rp "Enter a character: " c
if [ ${#c} -ne 1 ]; then
  echo "Please enter exactly one character."; exit 1
fi
case "$c" in
  [A-Z]) echo "Uppercase letter" ;;
  [a-z]) echo "Lowercase letter" ;;
  [0-9]) echo "Digit" ;;
  *) echo "Other character" ;;
esac
```

### 4. `practical7_sort_numbers.sh`

Save as `practical7_sort_numbers.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
read -rp "Enter numbers separated by spaces: " -a arr
if [ ${#arr[@]} -eq 0 ]; then
  echo "No numbers entered."; exit 1
fi
printf "%s\n" "${arr[@]}" | sort -n | tr '\n' ' '
echo
```

### 5. `practical7_check_file.sh`

Save as `practical7_check_file.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
read -rp "Enter filename: " f
if [ ! -e "$f" ]; then
  echo "File does not exist."; exit 1
fi
if [ -f "$f" ]; then
  echo "'$f' is an ordinary (regular) file."
else
  echo "'$f' is NOT an ordinary file."
fi
```

---

## Practical 8 — Judge database manager

Filename: `practical8_judgedb.sh`

This improved script uses a simple text-file DB with header line. It supports add/update/view/delete/summary operations. The script has been written to be reasonably robust — use the included menu to perform operations. (The full script is provided below.)

```bash
#!/usr/bin/env bash
set -euo pipefail
DB_FILE="judge_database.txt"
# Initialize DB (header only once)
if [ ! -f "$DB_FILE" ]; then
  echo "JudgeName|CourtName|City|Cases_judged|TotalCases" > "$DB_FILE"
fi

add_record() {
  read -rp "Judge Name: " jname
  read -rp "Court Name: " court
  read -rp "City: " city
  read -rp "Cases judged (integer): " cases
  read -rp "Total cases (integer): " total
  # input checks
  if ! [[ "$cases" =~ ^[0-9]+$ ]] || ! [[ "$total" =~ ^[0-9]+$ ]]; then
    echo "Cases and Total must be integers."; return
  fi
  echo "${jname}|${court}|${city}|${cases}|${total}" >> "$DB_FILE"
  echo "Added."
}

view_records() {
  column -t -s "|" "$DB_FILE"
}

update_record() {
  read -rp "Enter Judge Name to update: " name
  if ! grep -q "^${name}|" "$DB_FILE"; then echo "Not found."; return; fi
  tmp=$(mktemp)
  head -n1 "$DB_FILE" > "$tmp"
  tail -n +2 "$DB_FILE" | while IFS='|' read -r j c city cases total; do
    if [ "$j" = "$name" ]; then
      echo "Current: $j | $c | $city | $cases | $total"
      read -rp "New Court (enter to keep): " nc
      read -rp "New City (enter to keep): " ncity
      read -rp "New Cases judged (enter to keep): " ncases
      read -rp "New Total cases (enter to keep): " ntotal
      nc=${nc:-$c}
      ncity=${ncity:-$city}
      ncases=${ncases:-$cases}
      ntotal=${ntotal:-$total}
      echo "${j}|${nc}|${ncity}|${ncases}|${ntotal}" >> "$tmp"
    else
      echo "${j}|${c}|${city}|${cases}|${total}" >> "$tmp"
    fi
  done
  mv "$tmp" "$DB_FILE"
  echo "Updated."
}

delete_record() {
  read -rp "Enter Judge Name to delete: " name
  if ! grep -q "^${name}|" "$DB_FILE"; then echo "Not found."; return; fi
  tmp=$(mktemp)
  head -n1 "$DB_FILE" > "$tmp"
  grep -v "^${name}|" <(tail -n +2 "$DB_FILE") >> "$tmp"
  mv "$tmp" "$DB_FILE"
  echo "Deleted."
}

count_records(){
  tail -n +2 "$DB_FILE" | sed '/^$/d' | wc -l
}

find_highest(){
  awk -F'|' 'NR>1{ if($4+0 > mx){mx=$4; name=$1}} END{ if(mx=="") print "No data"; else print name" ("mx")" }' "$DB_FILE"
}

ahmedabad_total(){
  awk -F'|' 'BEGIN{sum=0} NR>1{ if(tolower($3)=="ahmedabad") sum+=($5+0)} END{print sum}' "$DB_FILE"
}

list_judges(){
  tail -n +2 "$DB_FILE" | cut -d'|' -f1 | sort
}

while true; do
  cat <<'MENU'

Judge DB Menu
1) Add
2) Update
3) View
4) Delete
5) Display count
6) Judge with highest cases judged
7) Total cases (Ahmedabad)
8) List judge names
9) Exit
MENU
  read -rp "Choice: " ch
  case "$ch" in
    1) add_record ;;
    2) update_record ;;
    3) view_records ;;
    4) delete_record ;;
    5) echo "Count: $(count_records)" ;;
    6) find_highest ;;
    7) ahmedabad_total ;;
    8) list_judges ;;
    9) exit 0 ;;
    *) echo "Invalid" ;;
  esac
  read -rp "Press Enter to continue..." _
  clear
done
```

---

## Practical 9 — Library Management System

Filename: `practical9_library.sh`

This is a simple text-file DB (pipe-separated). Operations: view (search), add, delete, count, exit.

```bash
#!/usr/bin/env bash
set -euo pipefail
DB_FILE="library.db"
[ -f "$DB_FILE" ] || touch "$DB_FILE"

while true; do
  cat <<'MENU'
Library Menu
1) View (search)
2) Add
3) Delete (by AccNo)
4) Count
5) Exit
MENU
  read -rp "Choice: " c
  case "$c" in
    1)
      read -rp "Search term (AccNo/Title/Author): " q
      grep -i -- "$q" "$DB_FILE" || echo "No matches"
      ;;
    2)
      read -rp "AccNo: " acc
      if grep -q "^${acc}|" "$DB_FILE"; then echo "AccNo exists"; else
        read -rp "Title: " title
        read -rp "Author: " author
        read -rp "Edition: " edition
        read -rp "Publisher: " pub
        echo "${acc}|${title}|${author}|${edition}|${pub}" >> "$DB_FILE"
        echo "Added"
      fi
      ;;
    3)
      read -rp "AccNo to delete: " acc
      if grep -q "^${acc}|" "$DB_FILE"; then
        grep -v "^${acc}|" "$DB_FILE" > tmp && mv tmp "$DB_FILE"
        echo "Deleted"
      else
        echo "Not found"
      fi
      ;;
    4)
      wc -l < "$DB_FILE" | awk '{print $1 " records"}' ;;
    5) exit 0 ;;
    *) echo "Invalid" ;;
  esac
  read -rp "Press Enter to continue..." _
  clear
done
```

---

## Final notes

* These scripts are intended for a standard Linux/Bash environment.
* If you want, I can also:

  * Provide a `.zip` of all scripts ready to download.
  * Convert menus to a single combined repository script.
  * Add unit-style tests for each script.

Happy scripting!
