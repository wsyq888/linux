---
name: "sogou-input-install"
description: "Installs Sogou Chinese Input Method on Ubuntu 22.04. Invoke when user wants to install Chinese input method on Ubuntu."
---

# Sogou Input Method Installer

This skill provides a complete guide to install Sogou Chinese Input Method on Ubuntu 22.04 LTS.

## Prerequisites

- Ubuntu 22.04 LTS (x86_64)
- Root privileges (sudo access)
- Internet connection

## Installation Steps

### Step 1: Download Sogou Input Method

Download the deb package from Ubuntu Kylin archive:

```bash
wget --user-agent="Mozilla/5.0 (X11; Ubuntu; Linux x86_64; rv:120.0) Gecko/20100101 Firefox/120.0" \
  --timeout=120 \
  -O sogoupinyin.deb \
  "http://archive.ubuntukylin.com/ukui/pool/main/s/sogouimebs/sogouimebs_2.0.0.38+0428.1_amd64.deb"
```

### Step 2: Install Fcitx Framework

```bash
sudo apt install -y fcitx fcitx-frontend-gtk2 fcitx-frontend-gtk3 fcitx-frontend-qt5 \
  fcitx-module-kimpanel fcitx-module-x11 libxtst6 im-config lsb-release \
  fcitx-ui-classic qml-module-qtquick2 libqt5quickwidgets5 libfcitx-qt5-1
```

### Step 3: Install Sogou Input Method

```bash
sudo dpkg -i sogoupinyin.deb
sudo apt install -f -y
```

### Step 4: Create Compatibility Symlinks

Ubuntu 22.04 uses newer library versions. Create symlinks for backward compatibility:

```bash
sudo ln -sf /usr/lib/x86_64-linux-gnu/libidn.so.12 /usr/lib/x86_64-linux-gnu/libidn.so.11
sudo ln -sf /usr/lib/x86_64-linux-gnu/libldap-2.5.so.0 /usr/lib/x86_64-linux-gnu/libldap-2.4.so.2
sudo ln -sf /usr/lib/x86_64-linux-gnu/liblber-2.5.so.0 /usr/lib/x86_64-linux-gnu/liblber-2.4.so.2
```

### Step 5: Configure Environment Variables

Create `~/.xprofile` for GUI session variables:

```bash
cat > ~/.xprofile << 'EOF'
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS=@im=fcitx
EOF
```

Add to `~/.bashrc` for terminal sessions:

```bash
cat >> ~/.bashrc << 'EOF'
export GTK_IM_MODULE=fcitx
export QT_IM_MODULE=fcitx
export XMODIFIERS=@im=fcitx
EOF
```

Update `~/.pam_environment` for global login:

```bash
echo "GTK_IM_MODULE   DEFAULT=fcitx" >> ~/.pam_environment
echo "QT_IM_MODULE    DEFAULT=fcitx" >> ~/.pam_environment
echo "XMODIFIERS      DEFAULT=@im=fcitx" >> ~/.pam_environment
```

### Step 6: Remove IBus Conflict

```bash
sudo apt purge -y ibus
sudo apt autoremove -y
```

### Step 7: Set Fcitx as Default Input Method

```bash
im-config -n fcitx
```

### Step 8: Start Fcitx

```bash
fcitx &
```

## Post-Installation

1. **Restart your session** (log out and log back in)
2. Use `Ctrl + Space` to toggle between Chinese and English input
3. Use `Ctrl + Shift` to switch between different input methods

## Troubleshooting

### Symptom: No tray icon visible

**Solution:** Ensure you have logged out and logged back in. Check environment variables:

```bash
echo $GTK_IM_MODULE $QT_IM_MODULE $XMODIFIERS
```

Expected output: `fcitx fcitx @im=fcitx`

### Symptom: Sogou IME service fails to start

**Solution:** Verify the compatibility symlinks exist:

```bash
ls -la /usr/lib/x86_64-linux-gnu/libidn.so.11 /usr/lib/x86_64-linux-gnu/libldap-2.4.so.2
```

### Symptom: Can't type Chinese in specific applications

**Solution:** Restart the application after logging back in. If issues persist, check the application's input method settings.

## Verification

Verify installation:

```bash
dpkg -l | grep sogouimebs
```

Expected output should show `sogouimebs` package installed.

Check fcitx status:

```bash
fcitx-remote
```

Expected output: `2` (active) or `1` (inactive)
