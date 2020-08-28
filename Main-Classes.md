## DPEditor
* editorId: < uuid >
* title: < varchar >
* dpChart: [< DPChart >]
* dpPerformer: [< DPPerformer >]

## DPChart
* chartId: < uuid >
* chartNumber: < Integer >
* title: < varchar >
* counts: < Integer >

## DPPerformer --> Extends PaperJS < PointText >
* performerId: < uuid >
* drillNumber: < Integer >
* dpPosition: {} --> See position breakdown below

## Position Breakdown
{  
    chartId: [< PaperJS Point >], // array length = # of Counts in specific chart + 1 for the starting position (index 0)  
    chartId: [< PaperJS Point >],  
...  
    chartId: [< PaperJS Point >]  
}  
// Index 0 = initial position for the chart  
// Read the index/position as: "After < index_# > count(s), the performer should be at position < index_value >"  
// The last count position in the chart will be the same exact position as the Initial Position for the next chart.  
// The order in the dpPosition structure is not guaranteed to be the order of the charts. The dpEditor.dpChart array tracks the order and dpEditor will also track the activeChart