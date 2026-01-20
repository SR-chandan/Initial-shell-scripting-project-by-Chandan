# Initial-shell-scripting-project-by-Chandan
#chandan-linux-shell-project
#!/bin/bash

# ===============================
# Author  : Chandan
# Purpose : File & Folder Manager
# ===============================

set -x
set -e
set -o pipefail 

BASE_DIR="my_folder"
LOG_DIR="logs"
LOG_FILE="$LOG_DIR/script.log"

# Create log directory if not exists
mkdir -p "$LOG_DIR"

# Logging function
log() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" | tee -a "$LOG_FILE"
}

# Create folder
create_folder() {
    if [[ -d "$BASE_DIR" ]]; then
        log "Folder '$BASE_DIR' already exists."
    else
        mkdir "$BASE_DIR"
        log "Folder '$BASE_DIR' created."
    fi
}

# Delete folder
delete_folder() {
    if [[ -d "$BASE_DIR" ]]; then
        rmdir "$BASE_DIR" 2>/dev/null || {
            log "Folder not empty. Deleting forcefully."
            rm -rf "$BASE_DIR"
        }
        log "Folder '$BASE_DIR' deleted."
    else
        log "Folder '$BASE_DIR' does not exist."
    fi
}

# Create file
create_file() {
    local filename="$BASE_DIR/chandan.txt"
    touch "$filename"
    log "File 'chandan.txt' created inside $BASE_DIR."
}

# Delete file
delete_file() {
    local filename="$BASE_DIR/chandan.txt"
    if [[ -f "$filename" ]]; then
        rm "$filename"
        log "File 'chandan.txt' deleted."
    else
        log "File 'chandan.txt' does not exist."
    fi
}

# Display menu
show_menu() {
    echo "==============================="
    echo " Linux File Manager - Chandan"
    echo "==============================="
    echo "1. Create Folder"
    echo "2. Create File"
    echo "3. Delete File"
    echo "4. Delete Folder"
    echo "5. Show Current Directory"
    echo "6. List Files"
    echo "7. Exit"
    echo "==============================="
}

# Main loop
while true; do
    show_menu
    read -p "Enter your choice: " choice

    case $choice in
        1) create_folder ;;
        2) create_file ;;
        3) delete_file ;;
        4) delete_folder ;;
        5) pwd ;;
        6) ls -l ;;
        7)
            log "Script exited by user."
            exit 0
            ;;
        *)
            echo "Invalid choice!"
            ;;
    esac
done
#!/bin/bash

# ===============================
# Author  : Chandan
# Purpose : File & Folder Manager
# ===============================

set -euo pipefail

BASE_DIR="my_folder"
LOG_DIR="logs"
LOG_FILE="$LOG_DIR/script.log"

# Create log directory if not exists
mkdir -p "$LOG_DIR"

# Logging function
log() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" | tee -a "$LOG_FILE"
}

# Create folder
create_folder() {
    if [[ -d "$BASE_DIR" ]]; then
        log "Folder '$BASE_DIR' already exists."
    else
        mkdir "$BASE_DIR"
        log "Folder '$BASE_DIR' created."
    fi
}

# Delete folder
delete_folder() {
    if [[ -d "$BASE_DIR" ]]; then
        rmdir "$BASE_DIR" 2>/dev/null || {
            log "Folder not empty. Deleting forcefully."
            rm -rf "$BASE_DIR"
        }
        log "Folder '$BASE_DIR' deleted."
    else
        log "Folder '$BASE_DIR' does not exist."
    fi
}

# Create file
create_file() {
    local filename="$BASE_DIR/chandan.txt"
    touch "$filename"
    log "File 'chandan.txt' created inside $BASE_DIR."
}

# Delete file
delete_file() {
    local filename="$BASE_DIR/chandan.txt"
    if [[ -f "$filename" ]]; then
        rm "$filename"
        log "File 'chandan.txt' deleted."
    else
        log "File 'chandan.txt' does not exist."
    fi
}

# Display menu
show_menu() {
    echo "==============================="
    echo " Linux File Manager - Chandan"
    echo "==============================="
    echo "1. Create Folder"
    echo "2. Create File"
    echo "3. Delete File"
    echo "4. Delete Folder"
    echo "5. Show Current Directory"
    echo "6. List Files"
    echo "7. Exit"
    echo "==============================="
}

# Main loop
while true; do
    show_menu
    read -p "Enter your choice: " choice

    case $choice in
        1) create_folder ;;
        2) create_file ;;
        3) delete_file ;;
        4) delete_folder ;;
        5) pwd ;;
        6) ls -l ;;
        7)
            log "Script exited by user."
            exit 0
            ;;
        *)
            echo "Invalid choice!"
            ;;
    esac
done
