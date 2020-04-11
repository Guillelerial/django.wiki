# Introduction

Types of tests: 

## Goals on testing
Consistency of the code over time
Robustness and ability to properly handle user-driven events
Quality of code

## Types of tests

Main: unit test and integration tests.

UI testing
Functional testing
Regression testing
Load testing
Security testing
Compatibility testing
etc

## What to test on django

custom views and extended view logic
Models and their methods
Custom helpers and middelware
Results of template rendering

## Avoid testing on django

Built in django views
Files such as urls.py or settings.py
The django admin panel
Classes based mostly off highly geneic built-ins


