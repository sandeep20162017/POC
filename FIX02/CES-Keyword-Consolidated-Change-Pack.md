# CES Keyword Column - Consolidated Change Pack (Vehicle, Make vs Buy, Rebuilt Parts)

58 changes. Adds a **Keyword** column before Description to every material table, for all three estimate domains. Order: Model, Controller, Views. Apply in number order.

**Anchors verified 58/58**: each ANCHOR appears exactly once in its CESDEV file, and no two anchors in the same file overlap. Not compiled or run.

## Scope

| Domain | Screens |
|---|---|
| Vehicle | Materials Estimate Report, Full Estimate Report, Cost Estimate tab |
| Make vs Buy | Materials Estimate Report, Full Estimate Report, Cost Estimate tab |
| Rebuilt Parts | Cost Estimate tab, Full Estimate Report (Rebuilt Parts and Stock Coded lists) |

## Layers

- **Model**: one property, `MaterialLineItem.Keyword` (shared by all three domains).
- **Controller**: one helper `AddMaterialKeywordsAsync` plus five call sites (ViewReport for Vehicle and Make vs Buy; `GetTotalCostInEstimates` for Vehicle, Make vs Buy and Rebuilt).
- **Views**: the tables are rendered either by Razor (Materials reports, Vehicle Full report) or by inline JavaScript from the JSON (cost tabs, Make vs Buy Full report, Rebuilt reports). All JavaScript is inline in these views.
- **Common JS / EditorTemplates / partials shared elsewhere**: none are touched. No `wwwroot` script, no EditorTemplate and no other shared partial renders these tables.
- **Database**: no changes. Keyword comes from existing columns.

**Keyword source**

- Stock lines: `StockCodedParts.PartType` (upper case).
- Rebuilt lines: `RbMasterlist.Keyword`, joined on `RebuiltStockNum = ScPartsUsed.MmsRebuiltCode`.
- Non-stock lines: "-" (no keyword).

## How to use

- **MODIFY**: replace the ANCHOR with CODE. **ADD_BEFORE**: insert CODE directly before the ANCHOR and keep the ANCHOR.
- Test on DEV first.

## Contents

| Changes | Layer | File |
|---|---|---|
| 1-1 | Model | `Models/Parts/TotalCostInEstimates.cs` |
| 2-7 | Controller | `Controllers/Parts/TotalCostController.cs` |
| 8-14 | View | `Views/Shared/_Vehicle_MaterialsEstimateReport.cshtml` |
| 15-21 | View | `Views/Shared/_Vehicle_FullEstimateReport.cshtml` |
| 22-27 | View | `Views/Shared/_VehicleTotalCost.cshtml` |
| 28-34 | View | `Views/Shared/_MakeVsBuy_MaterialsEstimateReport.cshtml` |
| 35-40 | View | `Views/Shared/_MakeVsBuy_FullEstimateReport.cshtml` |
| 41-46 | View | `Views/Shared/_MakeVsBuyTotalCost.cshtml` |
| 47-52 | View | `Views/Shared/_RebuiltPartTotalCost.cshtml` |
| 53-58 | View | `Views/Shared/_RbPart_FullEstimateReportPdf.cshtml` |


---

## Model changes

### CHANGE 1: Model - Keyword property
**File:** `Models/Parts/TotalCostInEstimates.cs`
**OP:** MODIFY

**ANCHOR (verbatim):**
```csharp
        public string StockCode { get; set; }
        public string Description { get; set; }
        public decimal Quantity { get; set; }
```

**CODE:**
```csharp
        public string StockCode { get; set; }
        public string Keyword { get; set; }   // Stock: StockCodedParts.PartType; Rebuilt: RbMasterlist.Keyword
        public string Description { get; set; }
        public decimal Quantity { get; set; }
```

**WHY:** Carries the keyword on each material line. Shared by Vehicle and Make vs Buy; other views ignore it.


---

## Controller changes

### CHANGE 2: Controller - keyword helper
**File:** `Controllers/Parts/TotalCostController.cs`
**OP:** ADD_BEFORE

**ANCHOR (verbatim):**
```csharp
        private string GetReportViewName(string reportType)
```

**CODE:**
```csharp
        // Keyword per material line:
        //   Stock   -> StockCodedParts.PartType (the "Keyword" column in the Stock Coded grid)
        //   Rebuilt -> RbMasterlist.Keyword     (the "KeyWord" column in the Rebuilt grid)
        private async Task AddMaterialKeywordsAsync(List<MaterialLineItem> lines, string id, string linkType)
        {
            if (lines == null || lines.Count == 0) return;

            var stock = lines.Where(l => l.Type == "Stock" && !string.IsNullOrWhiteSpace(l.StockCode)).ToList();
            if (stock.Count > 0)
            {
                var codes = stock.Select(l => l.StockCode).Distinct().ToList();
                var rows = await _dbConnection.QueryAsync<dynamic>(
                    @"SELECT MmsStockCode AS Code, UPPER(ISNULL(PartType, '')) AS Keyword
                      FROM SBCES.StockCodedParts
                      WHERE MmsStockCode IN @Codes",
                    new { Codes = codes });

                var map = rows.ToDictionary(r => (string)r.Code, r => (string)r.Keyword, StringComparer.OrdinalIgnoreCase);
                foreach (var l in stock)
                    if (map.TryGetValue(l.StockCode, out var keyword)) l.Keyword = keyword;
            }

            var rebuilt = lines.Where(l => l.Type == "Rebuilt" && !string.IsNullOrWhiteSpace(l.StockCode)).ToList();
            if (rebuilt.Count > 0)
            {
                var rows = await _dbConnection.QueryAsync<dynamic>(
                    @"SELECT SUS.MMSStockCode AS Code, MIN(UPPER(ISNULL(RB.Keyword, ''))) AS Keyword
                      FROM SBCES.ScPartsUsed SUS
                      LEFT JOIN SBCES.RbMasterlist RB ON RB.RebuiltStockNum = SUS.MmsRebuiltCode
                      WHERE SUS.LinkCode = @Id AND SUS.LinkType = @LinkType AND SUS.RebuiltPart = 'Y'
                      GROUP BY SUS.MMSStockCode",
                    new { Id = id, LinkType = linkType });

                var map = rows.ToDictionary(r => (string)r.Code, r => (string)r.Keyword, StringComparer.OrdinalIgnoreCase);
                foreach (var l in rebuilt)
                    if (map.TryGetValue(l.StockCode, out var keyword)) l.Keyword = keyword;
            }
        }
```

**WHY:** One helper for Vehicle (BUS) and Make vs Buy (MB); uses the same link filters as the report queries.

### CHANGE 3: Controller - Vehicle reports (ViewReport)
**File:** `Controllers/Parts/TotalCostController.cs`
**OP:** MODIFY

**ANCHOR (verbatim):**
```csharp
                // Vehicle (unchanged)
                MapDataToViewBag(costData, id, gridType);
```

**CODE:**
```csharp
                // Vehicle (unchanged)
                await AddMaterialKeywordsAsync(costData.MaterialLines, id, "BUS");
                MapDataToViewBag(costData, id, gridType);
```

**WHY:** Fills keywords for the server-rendered Vehicle reports (Materials Estimate Report, Full Estimate Report). If an earlier `AddStockKeywordsAsync` call line was applied, replace it with this line.

### CHANGE 4: Controller - Make vs Buy reports (ViewReport)
**File:** `Controllers/Parts/TotalCostController.cs`
**OP:** MODIFY

**ANCHOR (verbatim):**
```csharp
                    MapMakeVsBuyDataToViewBag(costData, id);
```

**CODE:**
```csharp
                    await AddMaterialKeywordsAsync(costData.MaterialLines, id, "MB");
                    MapMakeVsBuyDataToViewBag(costData, id);
```

**WHY:** Fills keywords for the server-rendered Make vs Buy reports (Materials Estimate Report).

### CHANGE 5: Controller - Vehicle JSON (on-screen table, Full report data)
**File:** `Controllers/Parts/TotalCostController.cs`
**OP:** MODIFY

**ANCHOR (verbatim):**
```csharp
                    var vehNscmodel = await GetTotalCostInVehicleEstimatesWithDetails(id, gridType);
                    return Json(vehNscmodel.ToDataSourceResult(request));
```

**CODE:**
```csharp
                    var vehNscmodel = await GetTotalCostInVehicleEstimatesWithDetails(id, gridType);
                    await AddMaterialKeywordsAsync(vehNscmodel.FirstOrDefault()?.MaterialLines, id, "BUS");
                    return Json(vehNscmodel.ToDataSourceResult(request));
```

**WHY:** `_VehicleTotalCost.cshtml` builds its tables in JavaScript from this JSON, so the keyword must be in `MaterialLines`.

### CHANGE 6: Controller - Make vs Buy JSON (on-screen table, Full report data)
**File:** `Controllers/Parts/TotalCostController.cs`
**OP:** MODIFY

**ANCHOR (verbatim):**
```csharp
                    var vehNscmodel = await GetTotalCostInMakeVsBuyEstimatesWithDetails(id, gridType);
                    return Json(vehNscmodel.ToDataSourceResult(request));
```

**CODE:**
```csharp
                    var vehNscmodel = await GetTotalCostInMakeVsBuyEstimatesWithDetails(id, gridType);
                    await AddMaterialKeywordsAsync(vehNscmodel.FirstOrDefault()?.MaterialLines, id, "MB");
                    return Json(vehNscmodel.ToDataSourceResult(request));
```

**WHY:** `_MakeVsBuyTotalCost.cshtml` and `_MakeVsBuy_FullEstimateReport.cshtml` build their tables in JavaScript from this JSON.

### CHANGE 7: Controller - Rebuilt Parts JSON (cost tab and Full report data)
**File:** `Controllers/Parts/TotalCostController.cs`
**OP:** MODIFY

**ANCHOR (verbatim):**
```csharp
                    var rbNscModel = await GetTotalCostInRebuiltPartsEstimatesWithDetails(id, gridType);
                    return Json(rbNscModel.ToDataSourceResult(request));
```

**CODE:**
```csharp
                    var rbNscModel = await GetTotalCostInRebuiltPartsEstimatesWithDetails(id, gridType);
                    // Rebuilt Part lines are linked by RebuiltStockNum, not by the RbMasterlistId passed in
                    var rbLinkCode = await _dbConnection.QueryFirstOrDefaultAsync<string>(
                        "SELECT RebuiltStockNum FROM SBCES.RbMasterlist WHERE RbMasterlistId = @Id", new { Id = id });
                    await AddMaterialKeywordsAsync(rbNscModel.FirstOrDefault()?.MaterialLines, rbLinkCode, "RB");
                    return Json(rbNscModel.ToDataSourceResult(request));
```

**WHY:** Both Rebuilt Parts screens build their material tables in JavaScript from this JSON. The helper needs the link code (`RebuiltStockNum`) that the line queries use, so it is resolved the same way `GetTotalCostInRebuiltPartsEstimatesWithDetails` does.


---

## View changes

### CHANGE 8: View - Vehicle Materials Estimate Report (header)
**File:** `Views/Shared/_Vehicle_MaterialsEstimateReport.cshtml`
**OP:** ADD_BEFORE

**ANCHOR (verbatim):**
```html
                                <th>Desc/Supp Name</th>
```

**CODE:**
```html
                                <th style="width:150px;">Keyword</th>
```

**WHY:** New column directly before Description.

### CHANGE 9: View - Vehicle Materials Estimate Report (row)
**File:** `Views/Shared/_Vehicle_MaterialsEstimateReport.cshtml`
**OP:** ADD_BEFORE

**ANCHOR (verbatim):**
```html
                                        <td>@(item.Description ?? "N/A")</td>
```

**CODE:**
```html
                                        <td>@(string.IsNullOrWhiteSpace((string)item.Keyword) ? "-" : (string)item.Keyword)</td>
```

**WHY:** Keyword, or "-" when the line has none.

### CHANGE 10: View - Vehicle Materials Estimate Report (Subtotal - Stock)
**File:** `Views/Shared/_Vehicle_MaterialsEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                                        <td colspan="7" style="text-align:right; font-weight:600;">Subtotal - Stock</td>
```

**CODE:**
```html
                                        <td colspan="8" style="text-align:right; font-weight:600;">Subtotal - Stock</td>
```

**WHY:** Table now has 9 columns; label spans 8.

### CHANGE 11: View - Vehicle Materials Estimate Report (Subtotal - Non-Stock)
**File:** `Views/Shared/_Vehicle_MaterialsEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                                        <td colspan="7" style="text-align:right; font-weight:600;">Subtotal - Non-Stock</td>
```

**CODE:**
```html
                                        <td colspan="8" style="text-align:right; font-weight:600;">Subtotal - Non-Stock</td>
```

**WHY:** Table now has 9 columns; label spans 8.

### CHANGE 12: View - Vehicle Materials Estimate Report (Subtotal - Rebuilt)
**File:** `Views/Shared/_Vehicle_MaterialsEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                                        <td colspan="7" style="text-align:right; font-weight:600;">Subtotal - Rebuilt</td>
```

**CODE:**
```html
                                        <td colspan="8" style="text-align:right; font-weight:600;">Subtotal - Rebuilt</td>
```

**WHY:** Table now has 9 columns; label spans 8.

### CHANGE 13: View - Vehicle Materials Estimate Report (GRAND TOTAL)
**File:** `Views/Shared/_Vehicle_MaterialsEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                                    <td colspan="7" style="text-align:right; font-weight:800; font-size:1.05em;">GRAND TOTAL</td>
```

**CODE:**
```html
                                    <td colspan="8" style="text-align:right; font-weight:800; font-size:1.05em;">GRAND TOTAL</td>
```

**WHY:** Table now has 9 columns; label spans 8.

### CHANGE 14: View - Vehicle Materials Estimate Report (empty message)
**File:** `Views/Shared/_Vehicle_MaterialsEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                                <tr><td colspan="8" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>
```

**CODE:**
```html
                                <tr><td colspan="9" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>
```

**WHY:** Empty message spans all 9 columns.

### CHANGE 15: View - Vehicle Full Estimate Report (header)
**File:** `Views/Shared/_Vehicle_FullEstimateReport.cshtml`
**OP:** ADD_BEFORE

**ANCHOR (verbatim):**
```html
                                <th>Desc/Supp Name</th>
```

**CODE:**
```html
                                <th style="width:150px;">Keyword</th>
```

**WHY:** New column directly before Description.

### CHANGE 16: View - Vehicle Full Estimate Report (row)
**File:** `Views/Shared/_Vehicle_FullEstimateReport.cshtml`
**OP:** ADD_BEFORE

**ANCHOR (verbatim):**
```html
                                        <td>@(item.Description ?? "N/A")</td>
```

**CODE:**
```html
                                        <td>@(string.IsNullOrWhiteSpace((string)item.Keyword) ? "-" : (string)item.Keyword)</td>
```

**WHY:** Keyword, or "-" when the line has none.

### CHANGE 17: View - Vehicle Full Estimate Report (Subtotal - Stock)
**File:** `Views/Shared/_Vehicle_FullEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                                        <td colspan="7" style="text-align:right; font-weight:600;">Subtotal - Stock</td>
```

**CODE:**
```html
                                        <td colspan="8" style="text-align:right; font-weight:600;">Subtotal - Stock</td>
```

**WHY:** Table now has 9 columns; label spans 8.

### CHANGE 18: View - Vehicle Full Estimate Report (Subtotal - Non-Stock)
**File:** `Views/Shared/_Vehicle_FullEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                                        <td colspan="7" style="text-align:right; font-weight:600;">Subtotal - Non-Stock</td>
```

**CODE:**
```html
                                        <td colspan="8" style="text-align:right; font-weight:600;">Subtotal - Non-Stock</td>
```

**WHY:** Table now has 9 columns; label spans 8.

### CHANGE 19: View - Vehicle Full Estimate Report (Subtotal - Rebuilt)
**File:** `Views/Shared/_Vehicle_FullEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                                        <td colspan="7" style="text-align:right; font-weight:600;">Subtotal - Rebuilt</td>
```

**CODE:**
```html
                                        <td colspan="8" style="text-align:right; font-weight:600;">Subtotal - Rebuilt</td>
```

**WHY:** Table now has 9 columns; label spans 8.

### CHANGE 20: View - Vehicle Full Estimate Report (GRAND TOTAL)
**File:** `Views/Shared/_Vehicle_FullEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                                    <td colspan="7" style="text-align:right; font-weight:800; font-size:1.05em;">GRAND TOTAL</td>
```

**CODE:**
```html
                                    <td colspan="8" style="text-align:right; font-weight:800; font-size:1.05em;">GRAND TOTAL</td>
```

**WHY:** Table now has 9 columns; label spans 8.

### CHANGE 21: View - Vehicle Full Estimate Report (empty message)
**File:** `Views/Shared/_Vehicle_FullEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                                <tr><td colspan="8" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>
```

**CODE:**
```html
                                <tr><td colspan="9" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>
```

**WHY:** Empty message spans all 9 columns.

### CHANGE 22: View - Vehicle Cost Estimate tab (on-screen) (header)
**File:** `Views/Shared/_VehicleTotalCost.cshtml`
**OP:** ADD_BEFORE

**ANCHOR (verbatim):**
```html
                                <th>Desc/Supp Name</th>
```

**CODE:**
```html
                                <th style="width:150px;">Keyword</th>
```

**WHY:** New column directly before Description.

### CHANGE 23: View - Vehicle Cost Estimate tab (on-screen) (row, JavaScript)
**File:** `Views/Shared/_VehicleTotalCost.cshtml`
**OP:** ADD_BEFORE

**ANCHOR (verbatim):**
```html
                '<td>' + (item.Description || 'N/A') + '</td>' +
```

**CODE:**
```html
                '<td>' + (item.Keyword || '-') + '</td>' +
```

**WHY:** Keyword from the JSON `MaterialLines`; '-' when empty.

### CHANGE 24: View - Vehicle Cost Estimate tab (on-screen) (subtotal rows, JavaScript)
**File:** `Views/Shared/_VehicleTotalCost.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                    '<td colspan="7" style="text-align:right; font-weight:600;">Subtotal - ' + type + '</td>' +
```

**CODE:**
```html
                    '<td colspan="8" style="text-align:right; font-weight:600;">Subtotal - ' + type + '</td>' +
```

**WHY:** Table now has 9 columns.

### CHANGE 25: View - Vehicle Cost Estimate tab (on-screen) (GRAND TOTAL, JavaScript)
**File:** `Views/Shared/_VehicleTotalCost.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
            '<td colspan="7" style="text-align:right; font-weight:800; font-size:1.05em;">GRAND TOTAL</td>' +
```

**CODE:**
```html
            '<td colspan="8" style="text-align:right; font-weight:800; font-size:1.05em;">GRAND TOTAL</td>' +
```

**WHY:** Table now has 9 columns.

### CHANGE 26: View - Vehicle Cost Estimate tab (on-screen) (empty message, markup)
**File:** `Views/Shared/_VehicleTotalCost.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                            <tr><td colspan="8" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>
```

**CODE:**
```html
                            <tr><td colspan="9" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>
```

**WHY:** Empty message spans all 9 columns.

### CHANGE 27: View - Vehicle Cost Estimate tab (on-screen) (empty message, JavaScript)
**File:** `Views/Shared/_VehicleTotalCost.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
            tbody.html('<tr><td colspan="8" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>');
```

**CODE:**
```html
            tbody.html('<tr><td colspan="9" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>');
```

**WHY:** Empty message spans all 9 columns.

### CHANGE 28: View - Make vs Buy Materials Estimate Report (header)
**File:** `Views/Shared/_MakeVsBuy_MaterialsEstimateReport.cshtml`
**OP:** ADD_BEFORE

**ANCHOR (verbatim):**
```html
                                <th>Desc/Supp Name</th>
```

**CODE:**
```html
                                <th style="width:150px;">Keyword</th>
```

**WHY:** New column directly before Description.

### CHANGE 29: View - Make vs Buy Materials Estimate Report (row)
**File:** `Views/Shared/_MakeVsBuy_MaterialsEstimateReport.cshtml`
**OP:** ADD_BEFORE

**ANCHOR (verbatim):**
```html
                                        <td>@(item.Description ?? "N/A")</td>
```

**CODE:**
```html
                                        <td>@(string.IsNullOrWhiteSpace((string)item.Keyword) ? "-" : (string)item.Keyword)</td>
```

**WHY:** Keyword, or "-" when the line has none.

### CHANGE 30: View - Make vs Buy Materials Estimate Report (Subtotal - Stock)
**File:** `Views/Shared/_MakeVsBuy_MaterialsEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                                        <td colspan="7" style="text-align:right; font-weight:600;">Subtotal - Stock</td>
```

**CODE:**
```html
                                        <td colspan="8" style="text-align:right; font-weight:600;">Subtotal - Stock</td>
```

**WHY:** Table now has 9 columns; label spans 8.

### CHANGE 31: View - Make vs Buy Materials Estimate Report (Subtotal - Non-Stock)
**File:** `Views/Shared/_MakeVsBuy_MaterialsEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                                        <td colspan="7" style="text-align:right; font-weight:600;">Subtotal - Non-Stock</td>
```

**CODE:**
```html
                                        <td colspan="8" style="text-align:right; font-weight:600;">Subtotal - Non-Stock</td>
```

**WHY:** Table now has 9 columns; label spans 8.

### CHANGE 32: View - Make vs Buy Materials Estimate Report (Subtotal - Rebuilt)
**File:** `Views/Shared/_MakeVsBuy_MaterialsEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                                        <td colspan="7" style="text-align:right; font-weight:600;">Subtotal - Rebuilt</td>
```

**CODE:**
```html
                                        <td colspan="8" style="text-align:right; font-weight:600;">Subtotal - Rebuilt</td>
```

**WHY:** Table now has 9 columns; label spans 8.

### CHANGE 33: View - Make vs Buy Materials Estimate Report (GRAND TOTAL)
**File:** `Views/Shared/_MakeVsBuy_MaterialsEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                                    <td colspan="7" style="text-align:right; font-weight:800; font-size:1.05em;">GRAND TOTAL</td>
```

**CODE:**
```html
                                    <td colspan="8" style="text-align:right; font-weight:800; font-size:1.05em;">GRAND TOTAL</td>
```

**WHY:** Table now has 9 columns; label spans 8.

### CHANGE 34: View - Make vs Buy Materials Estimate Report (empty message)
**File:** `Views/Shared/_MakeVsBuy_MaterialsEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                                <tr><td colspan="8" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>
```

**CODE:**
```html
                                <tr><td colspan="9" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>
```

**WHY:** Empty message spans all 9 columns.

### CHANGE 35: View - Make vs Buy Full Estimate Report (header)
**File:** `Views/Shared/_MakeVsBuy_FullEstimateReport.cshtml`
**OP:** ADD_BEFORE

**ANCHOR (verbatim):**
```html
                                <th>Desc/Supp Name</th>
```

**CODE:**
```html
                                <th style="width:150px;">Keyword</th>
```

**WHY:** New column directly before Description.

### CHANGE 36: View - Make vs Buy Full Estimate Report (row, JavaScript)
**File:** `Views/Shared/_MakeVsBuy_FullEstimateReport.cshtml`
**OP:** ADD_BEFORE

**ANCHOR (verbatim):**
```html
                '<td>' + (item.Description || 'N/A') + '</td>' +
```

**CODE:**
```html
                '<td>' + (item.Keyword || '-') + '</td>' +
```

**WHY:** Keyword from the JSON `MaterialLines`; '-' when empty.

### CHANGE 37: View - Make vs Buy Full Estimate Report (subtotal rows, JavaScript)
**File:** `Views/Shared/_MakeVsBuy_FullEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                    '<td colspan="7" style="text-align:right; font-weight:600;">Subtotal - ' + type + '</td>' +
```

**CODE:**
```html
                    '<td colspan="8" style="text-align:right; font-weight:600;">Subtotal - ' + type + '</td>' +
```

**WHY:** Table now has 9 columns.

### CHANGE 38: View - Make vs Buy Full Estimate Report (GRAND TOTAL, JavaScript)
**File:** `Views/Shared/_MakeVsBuy_FullEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
            '<td colspan="7" style="text-align:right; font-weight:800; font-size:1.05em;">GRAND TOTAL</td>' +
```

**CODE:**
```html
            '<td colspan="8" style="text-align:right; font-weight:800; font-size:1.05em;">GRAND TOTAL</td>' +
```

**WHY:** Table now has 9 columns.

### CHANGE 39: View - Make vs Buy Full Estimate Report (empty message, markup)
**File:** `Views/Shared/_MakeVsBuy_FullEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                            <tr><td colspan="8" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>
```

**CODE:**
```html
                            <tr><td colspan="9" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>
```

**WHY:** Empty message spans all 9 columns.

### CHANGE 40: View - Make vs Buy Full Estimate Report (empty message, JavaScript)
**File:** `Views/Shared/_MakeVsBuy_FullEstimateReport.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
            tbody.html('<tr><td colspan="8" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>');
```

**CODE:**
```html
            tbody.html('<tr><td colspan="9" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>');
```

**WHY:** Empty message spans all 9 columns.

### CHANGE 41: View - Make vs Buy Cost Estimate tab (on-screen) (header)
**File:** `Views/Shared/_MakeVsBuyTotalCost.cshtml`
**OP:** ADD_BEFORE

**ANCHOR (verbatim):**
```html
                                <th>Description</th>
```

**CODE:**
```html
                                <th style="width:150px;">Keyword</th>
```

**WHY:** New column directly before Description.

### CHANGE 42: View - Make vs Buy Cost Estimate tab (on-screen) (row, JavaScript)
**File:** `Views/Shared/_MakeVsBuyTotalCost.cshtml`
**OP:** ADD_BEFORE

**ANCHOR (verbatim):**
```html
                '<td>' + (item.Description || 'N/A') + '</td>' +
```

**CODE:**
```html
                '<td>' + (item.Keyword || '-') + '</td>' +
```

**WHY:** Keyword from the JSON `MaterialLines`; '-' when empty.

### CHANGE 43: View - Make vs Buy Cost Estimate tab (on-screen) (subtotal rows, JavaScript)
**File:** `Views/Shared/_MakeVsBuyTotalCost.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                    '<td colspan="7" style="text-align:right; font-weight:600;">Subtotal - ' + type + '</td>' +
```

**CODE:**
```html
                    '<td colspan="8" style="text-align:right; font-weight:600;">Subtotal - ' + type + '</td>' +
```

**WHY:** Table now has 9 columns.

### CHANGE 44: View - Make vs Buy Cost Estimate tab (on-screen) (GRAND TOTAL, JavaScript)
**File:** `Views/Shared/_MakeVsBuyTotalCost.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
            '<td colspan="7" style="text-align:right; font-weight:800; font-size:1.05em;">GRAND TOTAL</td>' +
```

**CODE:**
```html
            '<td colspan="8" style="text-align:right; font-weight:800; font-size:1.05em;">GRAND TOTAL</td>' +
```

**WHY:** Table now has 9 columns.

### CHANGE 45: View - Make vs Buy Cost Estimate tab (on-screen) (empty message, markup)
**File:** `Views/Shared/_MakeVsBuyTotalCost.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                            <tr><td colspan="8" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>
```

**CODE:**
```html
                            <tr><td colspan="9" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>
```

**WHY:** Empty message spans all 9 columns.

### CHANGE 46: View - Make vs Buy Cost Estimate tab (on-screen) (empty message, JavaScript)
**File:** `Views/Shared/_MakeVsBuyTotalCost.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
            tbody.html('<tr><td colspan="8" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>');
```

**CODE:**
```html
            tbody.html('<tr><td colspan="9" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>');
```

**WHY:** Empty message spans all 9 columns.

### CHANGE 47: View - Rebuilt Parts Cost Estimate tab (on-screen) (header)
**File:** `Views/Shared/_RebuiltPartTotalCost.cshtml`
**OP:** ADD_BEFORE

**ANCHOR (verbatim):**
```html
                                <th>Description</th>
```

**CODE:**
```html
                                <th style="width:150px;">Keyword</th>
```

**WHY:** New column directly before Description.

### CHANGE 48: View - Rebuilt Parts Cost Estimate tab (on-screen) (row, JavaScript)
**File:** `Views/Shared/_RebuiltPartTotalCost.cshtml`
**OP:** ADD_BEFORE

**ANCHOR (verbatim):**
```html
                '<td>' + (item.Description || 'N/A') + '</td>' +
```

**CODE:**
```html
                '<td>' + (item.Keyword || '-') + '</td>' +
```

**WHY:** Keyword from the JSON `MaterialLines`; '-' when empty.

### CHANGE 49: View - Rebuilt Parts Cost Estimate tab (on-screen) (subtotal rows, JavaScript)
**File:** `Views/Shared/_RebuiltPartTotalCost.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                    '<td colspan="7" style="text-align:right; font-weight:600;">Subtotal - ' + type + '</td>' +
```

**CODE:**
```html
                    '<td colspan="8" style="text-align:right; font-weight:600;">Subtotal - ' + type + '</td>' +
```

**WHY:** Table now has 9 columns.

### CHANGE 50: View - Rebuilt Parts Cost Estimate tab (on-screen) (GRAND TOTAL, JavaScript)
**File:** `Views/Shared/_RebuiltPartTotalCost.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
            '<td colspan="7" style="text-align:right; font-weight:800; font-size:1.05em;">GRAND TOTAL</td>' +
```

**CODE:**
```html
            '<td colspan="8" style="text-align:right; font-weight:800; font-size:1.05em;">GRAND TOTAL</td>' +
```

**WHY:** Table now has 9 columns.

### CHANGE 51: View - Rebuilt Parts Cost Estimate tab (on-screen) (empty message, markup)
**File:** `Views/Shared/_RebuiltPartTotalCost.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
                            <tr><td colspan="8" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>
```

**CODE:**
```html
                            <tr><td colspan="9" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>
```

**WHY:** Empty message spans all 9 columns.

### CHANGE 52: View - Rebuilt Parts Cost Estimate tab (on-screen) (empty message, JavaScript)
**File:** `Views/Shared/_RebuiltPartTotalCost.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
            tbody.html('<tr><td colspan="8" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>');
```

**CODE:**
```html
            tbody.html('<tr><td colspan="9" style="text-align:center; color:#6c757d; padding:20px;">No material items found</td></tr>');
```

**WHY:** Empty message spans all 9 columns.

### CHANGE 53: View - Rebuilt Parts Full Estimate Report (Rebuilt Parts table header)
**File:** `Views/Shared/_RbPart_FullEstimateReportPdf.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
    var rbHead = '<tr><th style="width:0.9in">STOCK CODE</th><th>DESCRIPTION</th><th class="r">UNIT COST</th><th>CC</th><th class="c">QTY</th><th class="r">USAGE (%)</th><th class="r">TOTAL</th></tr>';
```

**CODE:**
```html
    var rbHead = '<tr><th style="width:0.9in">STOCK CODE</th><th style="width:0.9in">KEYWORD</th><th>DESCRIPTION</th><th class="r">UNIT COST</th><th>CC</th><th class="c">QTY</th><th class="r">USAGE (%)</th><th class="r">TOTAL</th></tr>';
```

**WHY:** Keyword column directly before Description in the Rebuilt Parts Material List.

### CHANGE 54: View - Rebuilt Parts Full Estimate Report (Rebuilt Parts table rows)
**File:** `Views/Shared/_RbPart_FullEstimateReportPdf.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
    return '<tr><td>' + esc(x.StockCode) + '</td><td>' + esc(x.Description) + '</td>' +
    '<td class="r">' + dec2(x.UnitCost) + '</td><td>' + esc(x.CC) + '</td>' +
    '<td class="c">' + qty(x.Quantity) + '</td>' +
    '<td class="r">' + dec2(x.PercentUsage) + ' %</td><td class="r">' + money(x.TotalCost) + '</td></tr>';
```

**CODE:**
```html
    return '<tr><td>' + esc(x.StockCode) + '</td><td>' + esc(x.Keyword) + '</td><td>' + esc(x.Description) + '</td>' +
    '<td class="r">' + dec2(x.UnitCost) + '</td><td>' + esc(x.CC) + '</td>' +
    '<td class="c">' + qty(x.Quantity) + '</td>' +
    '<td class="r">' + dec2(x.PercentUsage) + ' %</td><td class="r">' + money(x.TotalCost) + '</td></tr>';
```

**WHY:** Keyword cell before the Description cell.

### CHANGE 55: View - Rebuilt Parts Full Estimate Report (Rebuilt Parts table total row)
**File:** `Views/Shared/_RbPart_FullEstimateReportPdf.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
    ? '<tr class="sub"><td colspan="6">TOTAL REBUILT PART MATERIALS COST</td><td class="amt">' + money(sumBy(rebuilt, 'TotalCost')) + '</td></tr>' : '';
```

**CODE:**
```html
    ? '<tr class="sub"><td colspan="7">TOTAL REBUILT PART MATERIALS COST</td><td class="amt">' + money(sumBy(rebuilt, 'TotalCost')) + '</td></tr>' : '';
```

**WHY:** Total label spans the new 8th column.

### CHANGE 56: View - Rebuilt Parts Full Estimate Report (Stock Coded table header)
**File:** `Views/Shared/_RbPart_FullEstimateReportPdf.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
    var stHead = '<tr><th style="width:0.75in">STOCK CODE</th><th>DESCRIPTION</th><th class="r">MMS_COST</th><th>CC</th><th class="c">QTY</th><th class="r">USAGE (%)</th><th class="r">TOTAL</th></tr>';
```

**CODE:**
```html
    var stHead = '<tr><th style="width:0.75in">STOCK CODE</th><th style="width:0.9in">KEYWORD</th><th>DESCRIPTION</th><th class="r">MMS_COST</th><th>CC</th><th class="c">QTY</th><th class="r">USAGE (%)</th><th class="r">TOTAL</th></tr>';
```

**WHY:** Keyword column directly before Description in the Stock Coded Material List.

### CHANGE 57: View - Rebuilt Parts Full Estimate Report (Stock Coded table rows)
**File:** `Views/Shared/_RbPart_FullEstimateReportPdf.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
    return '<tr><td>' + esc(x.StockCode) + '</td><td>' + esc(x.Description) + '</td>' +
    '<td class="r">' + dec2(x.UnitCost) + '</td><td>' + esc(x.CC) + '</td>' +
    '<td class="c">' + qty(x.Quantity) + '</td><td class="r">' + dec2(x.PercentUsage) + ' %</td>' +
    '<td class="r">' + money(x.TotalCost) + '</td></tr>';
    }).join('');
    var last = (idx === all.length - 1);
```

**CODE:**
```html
    return '<tr><td>' + esc(x.StockCode) + '</td><td>' + esc(x.Keyword) + '</td><td>' + esc(x.Description) + '</td>' +
    '<td class="r">' + dec2(x.UnitCost) + '</td><td>' + esc(x.CC) + '</td>' +
    '<td class="c">' + qty(x.Quantity) + '</td><td class="r">' + dec2(x.PercentUsage) + ' %</td>' +
    '<td class="r">' + money(x.TotalCost) + '</td></tr>';
    }).join('');
    var last = (idx === all.length - 1);
```

**WHY:** Keyword cell before the Description cell.

### CHANGE 58: View - Rebuilt Parts Full Estimate Report (Stock Coded table total row)
**File:** `Views/Shared/_RbPart_FullEstimateReportPdf.cshtml`
**OP:** MODIFY

**ANCHOR (verbatim):**
```html
    ? '<tr class="sub"><td colspan="6">TOTAL STOCK CODED MATERIALS COST</td><td class="amt">' + money(sumBy(stock, 'TotalCost')) + '</td></tr>' : '';
```

**CODE:**
```html
    ? '<tr class="sub"><td colspan="7">TOTAL STOCK CODED MATERIALS COST</td><td class="amt">' + money(sumBy(stock, 'TotalCost')) + '</td></tr>' : '';
```

**WHY:** Total label spans the new 8th column.

---

## Test steps (DEV)

1. **Vehicle**: open an estimate with stock, non-stock and rebuilt lines. Check the Cost Estimate tab, Materials Estimate Report and Full Estimate Report. Keyword appears before Description; stock rows show the part type, rebuilt rows show the rebuilt keyword, non-stock shows "-".
2. **Make vs Buy**: repeat the three screens above.
3. **Rebuilt Parts**: open a rebuilt part estimate. Check the Cost Estimate tab and the Full Estimate Report (Rebuilt Parts and Stock Coded lists). The Non Stock Coded list is unchanged.
4. On every screen: Subtotal and GRAND TOTAL rows still sit under Total Cost; an estimate with no material shows the empty message across the full width.
5. Print layouts: check the page break and width of the reports (one extra column). Adjust the KEYWORD header width if needed.
6. Run Copy to Clipboard and Save to PDF on the Full reports.
