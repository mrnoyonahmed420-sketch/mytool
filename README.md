cat << 'EOF' > $HOME/bin/mytool
#!/bin/bash

# Colors
RED="\e[31m"
GREEN="\e[32m"
BLUE="\e[34m"
YELLOW="\e[33m"
CYAN="\e[36m"
RESET="\e[0m"

# Banner
banner() {
    clear
    echo -e "${CYAN}"
    echo "███████╗ ██████╗ ██╗   ██╗ ███╗   ██╗"
    echo "██╔════╝██╔═══██╗██║   ██║ ████╗  ██║"
    echo "█████╗  ██║   ██║██║   ██║ ██╔██╗ ██║"
    echo "██╔══╝  ██║   ██║██║   ██║ ██║╚██╗██║"
    echo "██║     ╚██████╔╝╚██████╔╝ ██║ ╚████║"
    echo "╚═╝      ╚═════╝  ╚═════╝  ╚═╝  ╚═══╝"
    echo -e "${GREEN}       🔹 NOYON AHMED 🔹${RESET}"
    echo
}

# Loading animation
loading() {
    echo -e "${YELLOW}Loading...${RESET}"
    for i in {1..15}; do
        echo -n "▉"
        sleep 0.05
    done
    echo
}

# Menu function
show_menu() {
    clear
    banner
    echo -e "${GREEN}========== Main Menu ==========${RESET}"
    echo -e "1) Say Hello"
    echo -e "2) Show Date & Time"
    echo -e "3) Termux User Info"
    echo -e "4) About Noyon (Facebook/Email/Phone)"
    echo -e "5) Random Joke"
    echo -e "6) System Info"
    echo -e "7) Network Test"
    echo -e "8) Exit"
    echo -e "${GREEN}================================${RESET}"
}

# Loop menu
while true; do
    show_menu
    read -p "Choose an option [1-8]: " choice
    case $choice in

        1)
            loading
            echo -e "${BLUE} WELCOME BACK | MY TOOLS 🎭 MASTER OF | TERMUX + KALI LINUX 💻!${RESET}"
            read -p "Press enter..."
            ;;

        2)
            loading
            echo -e "${CYAN}Date & Time: $(date)${RESET}"
            read -p "Press enter..."
            ;;

        3)
            loading
            echo -e "${CYAN}Developer Name: Noyon Ahmed $USER"
            echo -e "Home Dir : ##$HOME${RESET}"
            read -p "Press enter..."
            ;;

        4)
            loading
            echo -e "${YELLOW}===== Your Personal Info =====${RESET}"
            echo -e "Facebook : https://www.facebook.com/noyon.ahmed.hum"
            echo -e "Email    : mrnoyonahmed420@gmail.com"
            echo -e "Number   : 01342484457"
            echo -e "${YELLOW}==============================${RESET}"
            read -p "Press enter..."
            ;;

        5)
            loading
            joke=$(curl -sH "Accept: text/plain" https://icanhazdadjoke.com/)
            echo -e "${YELLOW}Joke: $joke${RESET}"
            read -p "Press enter..."
            ;;

        6)
            loading
            echo -e "${CYAN}System Info:${RESET}"
            echo -e "CPU   : $(uname -m)"
            echo -e "OS    : $(uname -o)"
            echo -e "Kernel: $(uname -r)"
            echo -e "RAM   : $(free -h | grep Mem | awk '{print $3 "/" $2}')"
            echo -e "Disk  : $(df -h / | tail -1 | awk '{print $3 "/" $2}')"
            read -p "Press enter..."
            ;;

        7)
            loading
            ping -c 4 google.com
            read -p "Press enter..."
            ;;

        8)
            echo -e "${RED}Exiting... Bye Boss Noyon!${RESET}"
            exit 0
            ;;

        *)
            echo -e "${RED}Invalid choice!${RESET}"
            read -p "Press enter..."
            ;;
    esac
done
EOF
