# Receipt Information Extraction using OCR and LLM

## Overview

This project implements an end-to-end pipeline to extract structured information from receipt images using OCR (Optical Character Recognition) .

The main objective is to convert a raw receipt image into a structured list of items and their corresponding prices. This can be used for expense tracking, bill splitting, or financial analysis.

## Pipeline Description

The system is composed of two main stages:

### 1. OCR Processing
- Input: receipt image
- Output: raw extracted text
- OCR engines used: EasyOCR

### 2. Information Extraction with LLM
- Input: OCR-generated text
- Output: structured data in the form of item-price pairs
- The model cleans and structures noisy OCR output

## Key Idea

Instead of relying on regex or manual parsing, this approach uses a language model to handle:
- Noisy OCR outputs
- Different receipt formats
- Missing or misread characters
- Mixed formatting and languages
