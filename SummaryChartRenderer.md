# SummaryChartRenderer

## Description

This class renders a ValueChart's Alternatives into a stacked bar chart that summarizes the utility of each Alternative based on objective weights, and the user determined scores assigned to the alternative' consequences. Each Alternative's value for each PrimitiveObjective is rendered into a rectangle whose height (or width depending on the orientation) is proportional to its (weight * userScore). The rectangles for each Alternative are aligned vertically (or horizontally, depending on the ValueChart's orientation) so that they form a stacked bar chart and act as a summary for that Alternative's total utility.

## Usage

## Methods

#### createSummaryChart(el: d3.Selection<any>, rows: RowData[]): void {

Parameters:
el - The element that is will be used as the parent of the summary chart.
rows - The data that the summary chart is going to represent. Must be of the type RowData.

Returns: void

Description: Creates the base containers and all elements for the Alternative Summary Chart of a ValueChart. It should be called when creating a summary chart for the first time, but not when updating as the basic framework of the chart never needs to be constructed again.


#### createSummaryChartRows(rowsContainer: d3.Selection<any>, boxesContainer: d3.Selection<any>, scoreTotalsContainer: d3.Selection<any>, rows: RowData[]): void {

Parameters:

rowsContainer - The 'g' element that contains/will contain the rows of the summary chart.

boxesContainer - The 'g' element that contains/will contain the alternatives boxes (these are transparent boxes above each alternative used to implement dragging, etc).

scoreTotalsContainer - The 'g' element that contains/will contain the score total sub-containers.

rows - The data to be used when constructing/updating the rows.

Returns: void

Description: This function creates the individual row (and cell) elements that make up the summary chart. There is one row for each primitive objective in the ValueChart, with the rows stacked on each other in order to create a stacked bar chart. It can create all of the summary chart rows for the first time, as well as update the summary chart rows by removing and adding rows to conform to the structure of the rows parameter. It also updates summary chart cells by adding or removing cells to conform to the rows parameter through a call to createSummaryChartCells.


#### createSummaryChartCells(stackedBarRows: d3.Selection<any>): void {

Parameters:

stackedBarRows - The collection of summary chart rows. Each one is a 'g' element that contains, or will contain, row cells.

Returns: void

Description: Creates or updates the cells that compose each row of the summary chart, and the bars for each user score in that cell (ie, in that intersection of Alternative and PrimitiveObjective).It updates existing cells by adding and removing cells to conform to the data assigned to each row. It updates user scores by adding and remove user scores to conform to the number of users assigned to each cell in the row data. Row data cannot be assigned in this method, which is why cells and user scores should ALWAYS be updated by calling createSummaryChartRows, rather than this method.


#### renderSummaryChart(width: number, height: number, rows: RowData[], viewOrientation: string): void {

Parameters:

width - The width the summary chart should be rendered in. Together with height this parameter determines the size of the summary chart.

height - The height the summary chart should be rendered in. Together with width this parameter determines the size of the summary chart. 

rows - The data that the summary chart is intended to display.

viewOrientation - The orientation the summary chart should be rendered with. Either 'vertical', or 'horizontal'.

Returns: void

Description: Positions and gives widths + heights to the elements created by the createSummaryChart method. It should be used to display the summary chart for the first time after creation, and to change the orientation of the summary chart. It does NOT update the data underlying the ValueChart, and as such should not be used in response to changes to the underlying row data. 


#### renderUtilityAxis(viewOrientation: string): void {

Parameters:

viewOrientation - The orientation the summary chart should be rendered with. Either 'vertical', or 'horizontal'.

Returns: void

Description: Renders the utility axis of the summary chart. Note that this will not override toggleUtilityAxis, which should be used to change the visibility of the utility axis.


#### renderSummaryChartRows(alternativeBoxes: d3.Selection<any>, scoreTotals: d3.Selection<any>, cells: d3.Selection<any>, userScores: d3.Selection<any>, viewOrientation: string): void {

Parameters:

alternativeBoxes -  The selection of alternatives boxes to be rendered.

alternativeBoxes -  The selection of score totals to be rendered.

cells - The selection of summary chart cells to be rendered. Each cell should have one user score per user.

userScores - The selection of user scores to be rendered. There should be one user score per alternative per user.

viewOrientation - The orientation the summary chart should be rendered with. Either 'vertical', or 'horizontal'.

Returns: void

Description: Positions and gives widths + heights to the elements created by createSummaryChartRows. Note that it does not position the row containers because the positions of the scores (and therefore row containers) is not absolute, but depends on the heights of other user scores.


#### renderScoreTotalLabels(scoreTotals: d3.Selection<any>, viewOrientation: string): void {

Parameters: 

scoreTotals - The selection of text elements being used as score totals. There should be one text element per user per alternative.

viewOrientation - The orientation the summary chart should be rendered with. Either 'vertical', or 'horizontal'.

Returns: void

Description: Positions and assigns the proper text to the summary chart's score labels that are displayed above each user's stacked bar for each alternative.


#### highlightBestUserScores() {

Parameters: None

Returns: void

Description: Changes the color of the score total label for the best alternative for each user to be yellow. There should be exactly one highlighted score total label per user.


#### renderSummaryChartCells(cells: d3.Selection<any>, userScores: d3.Selection<any>, viewOrientation: string): void {

Parameters:

cells - The selection of cells that are to be rendered. Each cell should have one user score per user.

userScores - The selection of userScores that are to be rendered. There should be one user score per alternative per user.

viewOrientation - The orientation the summary chart should be rendered with. Either 'vertical', or 'horizontal'.

Returns: void

Description: This function positions and gives widths + heights to the elements created by createSummaryChartCells.


#### toggleUtilityAxis(): void {

Parameters: None

Returns: void

Description: Display or hide the utility axis depending on the value of the displayScales attribute on the ValueChartDirective.


#### toggleScoreTotals(): void {

Parameters: None

Returns: void

Description: Display or hide the score totals depending on the value of the displayTotalScores attribute on the ValueChartDirective.
