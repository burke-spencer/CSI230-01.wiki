#!/bin/bash

# Storyline: Script to create a wireguard server
pFile="${the_client}-wg0.conf"

# Check for existing config file / if we want to override
if [[ -f "${pFile}" ]]
then 
        # Prompt if we need to overwrite the file
        echo "The file ${pFile} already exists."
        echo -n "Do you want to overwrite it? [y|N]"
        read to_overwrite

        if [[ "${to_overwrite}" == "N" || "${to_overwrite}" == "" || "${to_over>
        then
                echo "Exiting..."
                exit 0
        elif [[ "${to_overwrite}" == "y" ]]
        then
                echo "Creating the wireguard configuration file..."
        # If they don't specify y/N then error
        else
                echo "Invalid value"
                exit 1
        fi
fi
# Create a private key
p="$(wg genkey)"
echo "${p}" > /etc/wireguard/server_private.key

# Create a public key

pub="$(echo ${p} | wg pubkey)"
echo "${pub}" > /etc/wireguard/server_public.key

# Set the addresses
address="10.254.132.0/24"

# Set Server IP Addresses
ServerAddress="10.254.132.1/24"

# Set a listening port
lport="4282"

# Info to be used in client configuration
peerInfo="# ${address} 192.168.241.131:4282 ${pub} 8.8.8.8,1.1.1.1 1280 120 0.0.0.0/0"N

echo "${peerInfo}
[Interface]
Address = ${ServerAddress}
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o ens33 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o ens33 -j MASQUERADE
ListenPort = ${lport}
PrivateKey = ${p}
" > wg0.conf 
