## Add a user to a group
```
sudo dscl localhost -append /Local/Default/Groups/thegroupname GroupMembership theusername
sudo dscl localhost -append /Local/Default/Groups/newgroup GroupMembership testuser
```

# Docs and threads
   * https://ss64.com/osx/dscl.html
   * used this excellent thread: https://serverfault.com/questions/20702/how-do-i-create-user-accounts-from-the-terminal-in-mac-os-x-10-5


# Delete user 'newuser'

```
 sudo /usr/bin/dscl . -delete /Users/newuser
```
# Create User 'newuser'
First, find a unique UID for the user:
```
maxid=$(dscl . -list /Users UniqueID | awk 'BEGIN { max = 500; } { if ($2 > max) max = $2; } END { print max + 1; }')
newid=$((maxid+1))
or you can just look for free ones:
 sudo dscl . list /Users uid
 sudo dscl . list groups gid | grep staff
```

# Create the user

```
sudo dscl . -create /Users/newuser
sudo dscl . -create /Users/newuser UserShell /bin/bash
sudo dscl . -create /Users/newuser RealName “New User
sudo dscl . -create /Users/newuser UniqueID "53" # where "53 is the UID you found in the first step
sudo dscl . -create /Users/newuser PrimaryGroupID 20
sudo dscl . -create /Users/newuser NFSHomeDirectory /Local/Users/newuser
sudo dscl . -passwd /Users/newuser P@ss2wd55
add user to admin group: 
dscl . -append /Groups/admin GroupMembership newuser
```

# Create home dir and give permissions (because createhomedir doesn't work:

```
cp -R /System/Library/User\ Template/English.lproj /Users/newuser
chown -R newuser:staff /Users/newuser
if [[ "$(sw_vers -productVersion)" != 10.[0-5].* ]]; then
  # Set ACL on Drop Box in 10.6 and later
  chmod +a "user:newuser allow list,add_file,search,delete,add_subdirectory,delete_child,readattr,writeattr,readextattr,writeextattr,readsecurity,writesecurity,chown,file_inherit,directory_inherit" /Users/luser/Public/Drop\ Box
fi
```