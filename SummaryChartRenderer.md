# SummaryChartRenderer

## Description

This class renders a ValueChart's Alternatives into a stacked bar chart that summarizes the utility of each Alternative based on objective weights, and the user determined scores assigned to the alternative' consequences. Each Alternative's value for each PrimitiveObjective is rendered into a rectangle whose height (or width depending on the orientation) is proportional to its (weight * userScore). The rectangles for each Alternative are aligned vertically (or horizontally, depending on the ValueChart's orientation) so that they form a stacked bar chart and act as a summary for that Alternative's total utility.

## Usage

See inline comments for methods and method descriptions.