# Azure Traffic Manager Lab

## Goal
Route users to the closest web app in different Azure regions using Azure Traffic Manager.

## What I Did
- Created a resource group using Azure CLI
- Created two Linux App Service plans in Mexico Central and East US 2
- Deployed a web app in each region
- Created a Traffic Manager profile with the Performance routing method
- Added both web apps as Azure endpoints
- Tested DNS resolution with curl and nslookup

## Evidence
See `artifacts/azure-traffic-manager-lab.pdf` for screenshots, commands, and results.

## Skills Demonstrated
- DNS-based global traffic routing
- Azure CLI automation
