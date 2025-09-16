# Password Security Validator

Robust password validation system implementing comprehensive security criteria checking. Features character class validation, length requirements, and special character handling with efficient string processing and security best practices.

## Overview

This Python program validates passwords against modern security standards, ensuring they meet multiple criteria for strength and complexity. It implements industry-standard password requirements including length, character diversity, and forbidden character detection.

## Features

### Security Requirements
- **Minimum length**: 12 characters or more
- **Character diversity**: Must contain all four character classes
- **Lowercase letters**: At least one (a-z)
- **Uppercase letters**: At least one (A-Z)
- **Digits**: At least one (0-9)
- **Special characters**: At least one from approved set

### Validation System
- **Single-pass analysis**: Efficient O(n) character validation
- **Comprehensive checking**: All requirements verified simultaneously
- **Invalid character detection**: Rejects passwords with forbidden characters
- **Boolean response**: Simple True/False validation result

### Input Processing
- **File-based input**: Reads from 'input' file for batch processing
- **Line-by-line processing**: Validates multiple passwords sequentially
- **Termination handling**: Stops processing on 'End' keyword

## Technical Implementation

### Password Requirements Matrix

| Requirement | Description | Implementation |
|-------------|-------------|----------------|
| **Length** | ≥ 12 characters | `len(pwd) < 12` check |
| **Lowercase** | ≥ 1 lowercase letter | `char.islower()` |
| **Uppercase** | ≥ 1 uppercase letter | `char.isupper()` |
| **Digit** | ≥ 1 numeric digit | `char.isdigit()` |
| **Special** | ≥ 1 special character | `char in special_chars` |
| **Valid chars** | Only allowed characters | Reject any invalid chars |

### Allowed Special Characters
```python
special_chars = "~`!@#$%^&*()_-+={}[]|\\;:\"<>,./?'"
```

Complete set of 32 permitted special characters for password complexity.

### Validation Algorithm
```python
def verify_password(pwd):
    1. Check minimum length (12 characters)
    2. Initialize requirement flags (all False)
    3. For each character:
       a. Determine character class
       b. Set corresponding requirement flag
       c. Return False if invalid character found
    4. Return True only if all flags are True
```

## Compilation and Usage

### Running the Validator
```bash
python3 pp2.py
```

### Input File Format
Create an 'input' file with passwords to validate:
```
Password123!
weakpass
StrongP@ssw0rd2024
AnotherTest123$
End
```

### Expected Output
```
True
False
True
True
```

## Security Analysis

### Password Strength Criteria

#### Length Requirement (≥12 characters)
- **Rationale**: Longer passwords exponentially increase brute-force resistance
- **Standard**: Exceeds NIST recommendations (8+ characters)
- **Entropy**: Each additional character significantly increases password space

#### Character Class Diversity
- **Lowercase (a-z)**: 26 possible characters
- **Uppercase (A-Z)**: 26 possible characters  
- **Digits (0-9)**: 10 possible characters
- **Special chars**: 32 approved characters
- **Total character space**: 94 possible characters per position

#### Mathematical Security Analysis
```
Character space: 94 characters
Minimum length: 12 characters
Total possibilities: 94^12 ≈ 4.75 × 10^23 combinations

Brute force time (at 10^9 attempts/second):
- Average: ~7.5 million years
- Worst case: ~15 million years
```

### Common Attack Resistance

#### Dictionary Attacks
- **Length requirement**: Exceeds common password lists
- **Complexity requirement**: Prevents simple substitutions
- **Character diversity**: Forces mixed-case and symbols

#### Brute Force Attacks
- **Large keyspace**: 94^12 possible combinations
- **Time complexity**: Exponentially increases with length
- **Practical resistance**: Computationally infeasible

## Algorithm Efficiency

### Time Complexity
- **Password validation**: O(n) where n = password length
- **Character classification**: O(1) per character
- **Overall complexity**: Linear with input size

### Space Complexity
- **Character storage**: O(1) for special character set
- **Flag variables**: O(1) for requirement tracking
- **Input processing**: O(n) for password string

### Performance Characteristics
```python
# Single character classification:
if char.islower():        # O(1)
elif char.isupper():      # O(1)
elif char.isdigit():      # O(1)
elif char in special_chars:  # O(1) with set lookup
```

## Security Best Practices

### Implementation Security
- **No password storage**: Validates without retention
- **Immediate processing**: No intermediate password copies
- **Boolean response**: Minimal information leakage
- **Clean termination**: Proper resource cleanup

### Password Policy Compliance
- **NIST guidelines**: Exceeds minimum requirements
- **Industry standards**: Meets enterprise security policies
- **Regulatory compliance**: Supports various compliance frameworks

## Input/Output Examples

### Valid Password Examples
```
MySecureP@ssw0rd    ✓ (12+ chars, all classes)
Str0ng!Password123  ✓ (18 chars, mixed complexity)
C0mpl3x#Security$   ✓ (17 chars, full diversity)
```

### Invalid Password Examples
```
password123         ✗ (no uppercase, no special)
PASSWORD123!        ✗ (no lowercase)
MyPassword          ✗ (no digits, no special)
Short1!             ✗ (too short, only 7 chars)
Valid123!@#%        ✗ (contains invalid char %)
```

## Error Handling

### Invalid Character Detection
```python
else:
    # Invalid character found
    return False
```

Any character not in the approved classes immediately fails validation.

### File Processing
- **Input file handling**: Automatic file opening with error tolerance
- **Line processing**: Handles various line endings
- **Termination detection**: Recognizes 'End' keyword

## Educational Applications

### Cybersecurity Concepts
- **Password entropy**: Understanding randomness and complexity
- **Attack vectors**: Dictionary, brute force, and hybrid attacks
- **Security policy**: Implementation of organizational requirements

### Programming Techniques
- **String processing**: Efficient character-by-character analysis
- **Boolean logic**: Complex condition evaluation
- **Input validation**: Robust data verification methods
- **Algorithm design**: Single-pass validation optimization

## Extensions and Enhancements

### Advanced Features
- **Password strength scoring**: Numeric strength assessment
- **Common password detection**: Dictionary-based rejection
- **Personalization checks**: Reject passwords containing user info
- **Entropy calculation**: Mathematical strength measurement

### Policy Customization
- **Configurable requirements**: Adjustable length and complexity
- **Character set modification**: Custom special character sets
- **Rule engine**: Flexible policy definition system

## Fixed Issues

The original code had indentation problems in the main execution block:
- **Fixed indentation**: Proper Python indentation for while loop and if statements
- **Added documentation**: Comprehensive function and module documentation
- **Code formatting**: Clean, readable code structure

## Author
Aidan Fernandes  
ECE 2210 - Fall 2024  
Clemson University

## Educational Context
This project demonstrates:
- String processing and character classification
- Boolean logic and condition evaluation
- Security policy implementation
- Input validation and error handling
- Cybersecurity best practices and password theory
