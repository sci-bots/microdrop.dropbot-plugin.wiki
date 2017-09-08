<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [DropBot on-board diagnostic tests](#dropbot-on-board-diagnostic-tests)
  - [Run all tests](#run-all-tests)
  - [Test high voltage](#test-high-voltage)
  - [Test on-board feedback calibration](#test-on-board-feedback-calibration)
  - [Test for shorts between channels](#test-for-shorts-between-channels)
  - [Test all channels](#test-all-channels)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# DropBot on-board diagnostic tests

## Run all tests

**Insert DropBot test board before running tests.**

Run all DropBot on-board self-diagnostic tests.

Record test results as JSON and results summary as a Word document.

![Run all diagnostic tests](run_all_tests.gif)

------------------------------------------------------------------------

## Test high voltage

Test high voltage output generator.

![Test high voltage output](test_voltage.gif)

## Test on-board feedback calibration

Measure capacitance of on-board feedback calibration capacitors.

![Test on-board feedback calibration](test_on_board_feedback_calibration.gif)

## Test for shorts between channels

Apply a low voltage to each channel one at a time and detect any shorts with
other channels.

![Test for shorts between channels](test_shorts.gif)

## Test all channels

**Insert [[DropBot test board]] before running this test.**

![Test all channels](test_channels.gif)