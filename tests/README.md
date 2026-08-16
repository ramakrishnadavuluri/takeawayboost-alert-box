# Tests

This folder will contain repeatable checks used to verify that the TakeawayBoost Restaurant Alert Box behaves as expected.

Tests are different from experiments.

## Experiment

An experiment is used when we are trying to learn something or answer an engineering question.

Example:

Can the ESP32-C3 reconnect to Wi-Fi automatically after the connection is lost?

## Test

A test is used when we already know what the product should do and we want to verify that it still behaves correctly.

Example:

Given that Wi-Fi is disconnected, the device must reconnect within the defined retry behavior.

## Future Test Areas

Tests may eventually cover:

- Wi-Fi connection
- Wi-Fi reconnection
- order-event handling
- duplicate-order prevention
- LED behavior
- buzzer behavior
- acknowledge button behavior
- restart behavior
- communication failures
- firmware update behavior

## Engineering Rule

Experiments help us discover behavior.

Tests help us verify expected behavior.

Once a product behavior is defined, important behavior should eventually have a repeatable test.

## Day 1 Status

No hardware or firmware tests have been performed yet.