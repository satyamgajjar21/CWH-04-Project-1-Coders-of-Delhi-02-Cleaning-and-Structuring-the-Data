## Data Cleaning and Structuring Project

This project focuses on cleaning and structuring raw social network data to prepare it for friend recommendation systems such as a People You May Know feature. The notebook processes user data by removing invalid entries handling duplicates and applying relationship cleaning rules.

## Table of Contents

1. Introduction  
2. Objective  
3. Features  
4. Tech Stack  
5. Dataset Description  
6. Cleaning Steps Implemented  
7. Code Overview  
8. How To Run  
9. Output  
10. Author  

## Introduction

Raw user network data is often incomplete inconsistent or duplicated. This project demonstrates a clean workflow to transform such data into a reliable structured dataset ready to be used in recommendation engines or graph analysis.

## Objective

The goal is to improve data quality by  
• Removing users without valid IDs or names  
• Cleaning friend lists  
• Removing duplicate relationships  
• Ensuring consistent formatting  
• Preparing data for a People You May Know system

## Features

• Cleaning invalid user entries  
• Stripping whitespace and normalizing names  
• Removing duplicate friends  
• Removing self referencing friends  
• Returning a cleaned JSON structure ready for modeling  

## Tech Stack

• Python  
• Jupyter Notebook  
• json library  

## Dataset Description

The dataset contains  
• Users with attributes like name and id  
• A list of friends associated with each user  
• Text formatted JSON input  

The script ensures all entries are properly validated and structured.

## Cleaning Steps Implemented

The following transformations are performed  

• Remove users missing id or name  
• Split and clean friend strings  
• Remove empty values  
• Remove duplicates from friend lists  
• Remove cases where a user lists themselves as a friend  
• Ensure the final output is structured JSON  

## Code Overview

Key function used in the project

