# Laboratory Equipment Request System

A Microsoft Power Apps canvas application designed to simplify laboratory equipment inventory management and borrowing requests.

**Project status:** Working prototype (v0.1) — ongoing development.

## Project Overview

This project demonstrates how Microsoft Power Platform can digitalize a simple laboratory equipment borrowing process.

Users can browse laboratory equipment, check availability, view equipment details, and submit borrowing requests. Request records are stored in an Excel table using the Excel Online (Business) connector.

The application currently uses fictional sample data for development and testing.

## Application Screenshots

### Inventory Dashboard
![Inventory Dashboard](screenshots/inventory_dashboard.png)

### Equipment Details
![Equipment Details](screenshots/equipment_details.png)

### Equipment Request
![Equipment Request](screenshots/request_form.png)

## Technologies Used

- Microsoft Power Apps (Canvas App)
- Power Fx
- Excel Online (Business)
- Microsoft OneDrive
- GitHub

## Implemented Features

- Equipment inventory dashboard
- Search equipment by name
- Filter equipment by availability status
- Dynamic inventory summary (total, available, borrowed, maintenance)
- Equipment details screen
- Borrowing request form with automatically populated equipment ID, request ID, request date and initial Pending status
- Required fields for requester, expected return date and purpose
- Submission of requests to an Excel table
- Success and error notifications

## Application Workflow

1. Browse equipment in the inventory dashboard.
2. Select an item to view its details and availability.
3. Start a borrowing request for an available item.
4. Enter requester information, expected return date and purpose.
5. Submit the request.
6. Store the request in Excel with Pending status.

## Current Development Status

A successful end-to-end request submission has been tested and verified in Excel.

Further development is planned for:

- Return-date validation
- A My Requests screen
- Request approval and status management
- User experience improvements
- Additional testing and documentation

## Source Code

The repository contains Power Apps YAML source files exported from the canvas application.

The original Power Apps application is maintained separately in a university development environment. The repository is intended for code review and portfolio demonstration rather than direct deployment.

## Data and Privacy

All equipment and borrowing records used for demonstrations are fictional. University account credentials, private workbook connections and authentication details are not included in this repository.

## Project Purpose

This is an independent learning and portfolio project focused on low-code application development, data integration, process digitalization and practical business application workflows.
