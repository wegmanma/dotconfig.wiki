#FIDO2 via SSH with remote sudo

When using strict FIDO2 authentication for sudo, you cannot use SUDO when running on SSH. So it needs to be disabled while being connected via SSH.

On the ssh-server (the device you're connecting to), create such a script. PAM does not allow you to access your regular environment variables (like SSH_CONNECTION) to detect an SSH-Connection. It does provide a "PAM_RUSER" variable for a remote user, but this gets overwritten when activating sudo in the first place. So checking for sshd being the parent is our way. 

`/etc/security/check-ssh-user.sh`

```
#!/bin/sh

# Start with the current process ID
PID=$$

# Traverse up the process tree
while [ "$PID" -ne 1 ]; do
    # Get the parent process ID (PPID)
    PID=$(awk '{print $4}' /proc/$PID/stat 2>/dev/null)

    # Check if the process name is sshd
    if ps -o comm= -p "$PID" 2>/dev/null | grep -q sshd; then
        exit 0  # Found `sshd`, return success
    fi
done
exit 1  # No `sshd` found in the process tree
```

This script shall be called upon sudo-authentication, so this shall be our `/etc/pam.d/sudo` file
```
#%PAM-1.0
auth            include         system-auth
account         include         system-auth
session         include         system-auth
# If SSH session is detected, skip FIDO2 and allow password authentication
auth [success=1 default=ignore] pam_exec.so quiet /etc/security/check-ssh-user.sh
auth required   pam_u2f.so cue
auth requisite pam_unix.so try_first_pass
```
If the called script detects a ssh-session, 1 line is skipped, so the pam_u2f-call is omitted. PAM wants an alternative, so we tell it to accept the first password provided by unix itself.

