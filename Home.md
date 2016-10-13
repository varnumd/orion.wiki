# Welcome to the orion wiki!

## About add_nodes.py

The add_nodes.py script is designed to take in a list of nodes, along with their custom properties and NCM values, and add these to SolarWinds Orion NPM.  This assumes you're using SNMPv3 in your environment.

## Using add_nodes.py

1. Update the 'add_nodes.xlsx' spreadsheet with the node values and properties.  You're welcome to add new columns with your specific custom properties.
2. Update the 'add_nodes.py' script to include the name of our Orion NPM server and your SNMPv3 info.
3. Execute this script, providing your username and password.
4. The script will iterate through the spreadsheet, adding each node to Orion.
	- Adds node, pollers, custom properties, and NCM values

## Please note:

This script relies on the Orion SDK found here: https://github.com/solarwinds/OrionSDK

This is a crude script, without much for error handling.  It functions for my environment (v11.5), but may need modification for your particular setup.  Please use this for reference only.  I'm not responsible for damages or misuse.