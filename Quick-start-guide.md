<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [DropBot firmware updates](#dropbot-firmware-updates)
- [DropBot on-board diagnostic tests](#dropbot-on-board-diagnostic-tests)
  - [Comprehensive self-test report](#comprehensive-self-test-report)
  - [Test high voltage](#test-high-voltage)
  - [Test on-board feedback calibration](#test-on-board-feedback-calibration)
  - [Test for shorts between channels](#test-for-shorts-between-channels)
  - [Test all channels](#test-all-channels)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# DropBot firmware updates

The DropBot MicroDrop plugin automatically offers to update the DropBot
firmware if a new version is available.

For example:

  ![Update firmware](update_firmware.gif)


# DropBot on-board diagnostic tests

## Comprehensive self-test report

**IMPORTANT: Insert [[DropBot test board]] before running full test suite.**

From MicroDrop, it is possible to run all DropBot on-board self-diagnostic tests and generate a summary report.

The test results are recorded in JSON and a results summary is generated as a Word document.

The full set of self-tests may be launched as shown below:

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
