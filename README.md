cd ~/inet_4031_adduser_script

cat > README.md << 'MD'
# inet_4031_adduser_script

Automates creating Linux user accounts from an input file.

## How it works
- Reads colon-delimited lines from stdin:  
  `username:password:last:first:group1,group2` (use `-` for no groups)
- Creates the user with disabled-password, sets the password, then assigns groups.

## Usage
```bash
# Dry run (print commands only): comment out os.system lines in create-users.py
./create-users.py < create-users.input

# Real run (enable os.system lines)
sudo ./create-users.py < create-users.input
