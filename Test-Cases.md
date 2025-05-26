## Overview
This document outlines test cases and expected outcomes for the Firebase Functions Auto-Stop Billing extension. These tests are executed during development and subsequent deployments to ensure reliability and proper functionality.

## Life Cycle Testing

| Test ID | Test Case | Given | When | Then |
|---------|-----------|-------|------|------|
| **T01** | Extension installed first time | An existing Firebase project | I install the extension | The extension installs successfully |
| **T02** | Extension reinstalled after failure | An existing Firebase project AND the extension fails to install | I reinstall the extension | The extension installs successfully |
| **T03** | Extension updated | An existing Firebase project AND the extension (version X) is installed | I update the extension to version Y | The extension installs successfully |
| **T04** | Extension uninstalled | An existing Firebase project AND the extension is installed | I uninstall the extension | The extension components are removed successfully |

## Execution Testing

The following test cases are executed for each configuration strategy:
- **Strategy 1**: Billing account disconnection method
- **Strategy 2**: Service disabling method

### Strategy 1: Billing Account Disconnection

| Test ID | Test Case | Given | When | Then |
|---------|-----------|-------|------|------|
| **T05** | Threshold not reached | A project with the extension configured AND limit=1.0 (100%) AND strategy=1 | A message is received with threshold=0.99 (99%) | The extension discards the message with no action taken |
| **T06** | Threshold reached (equal) | A project with the extension configured AND limit=1.0 (100%) AND strategy=1 | A message is received with threshold=1.0 (100%) | The billing account is disconnected AND services are halted |
| **T07** | Threshold exceeded (greater) | A project with the extension configured AND limit=1.0 (100%) AND strategy=1 | A message is received with threshold>1.0 (>100%) | The billing account is disconnected AND services are halted |

### Strategy 2: Service Disabling

| Test ID | Test Case | Given | When | Then |
|---------|-----------|-------|------|------|
| **T08** | Threshold not reached | A project with the extension configured AND limit=1.0 (100%) AND strategy=2 | A message is received with threshold=0.99 (99%) | The extension discards the message with no action taken |
| **T09** | Services disabled (partial overlap) | A project with the extension configured AND limit=1.0 (100%) AND strategy=2 AND services enabled=[A,B,C,X,Y,Z] AND configured to disable=[X,Y,Z] | A message is received with threshold≥1.0 (≥100%) | Services enabled become [A,B,C] |
| **T10** | Services disabled (some not enabled) | A project with the extension configured AND limit=1.0 (100%) AND strategy=2 AND services enabled=[A,B,C,X] AND configured to disable=[X,Y,Z] | A message is received with threshold≥1.0 (≥100%) | Services enabled become [A,B,C] |

## Recovery Testing

These tests verify that the extension behaves correctly when billing is reconnected after being automatically disconnected.

| Test ID | Test Case | Given | When | Then |
|---------|-----------|-------|------|------|
| **T11** | Billing reconnected, threshold still exceeded | A project with the extension configured AND strategy=1 AND threshold≥1.0 AND billing account is disconnected | The billing account is reconnected AND a message is received | The billing account is disconnected again |
| **T12** | Billing reconnected, threshold adjusted | A project with the extension configured AND strategy=1 AND threshold<1.0 (readjusted) AND billing account is disconnected | The billing account is reconnected AND a message is received | The billing account is NOT disconnected |

## Notes

- All percentage values in parentheses are provided for clarity
- Strategy 1 tests verify that the billing account is properly disconnected
- Strategy 2 tests verify that specified services are disabled whilst leaving others intact
- Recovery tests ensure the extension continues to function correctly after manual intervention