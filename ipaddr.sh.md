#!/bin/bash

ip addr show ens33 | grep "inet\b" | awk '{print $2}' | cut -d/ -f1

