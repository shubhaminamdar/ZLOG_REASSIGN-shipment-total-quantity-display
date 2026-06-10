# Shipment Total Quantity — ZLOG_CHNGE_TRUCK_VEND

**Program:** `ZLOG_CHNGE_TRUCK_VEND`  
**System:** RD2  
**Path:** Standard reassignment (`p_rb2`) → Screen 9005 header details  

**Requirement:** Add read-only field **Shipment Total Quantity** on the Screen 9005 header. Value = summed quantity of all deliveries in the shipment, converted to **Vehicle Cap. UOM** (`GW_HEADER_SH-CARR_UOM`) using `UNIT_CONVERSION_SIMPLE`.

| # | Vehicle Cap. UOM | Delivery UOMs | Behaviour |
|---|------------------|---------------|-----------|
| 1 | Any | Same as cap UOM | Sum quantities as-is |
| 2 | MT | All KG | Convert each KG → MT, then sum |
| 3 | KG | All MT | Convert each MT → KG, then sum |
| 4 | MT | Mixed KG + MT | Convert KG lines → MT; sum all |
| 5 | KG | Mixed KG + MT | Convert MT lines → KG; sum all |

---

## 1. `ZLOG_REASSIGN_HEADER` (SE11) — Add component

| Field | Value |
|-------|-------|
| Component | `SHIP_TOT_QTY` |
| Component Type | `LFIMG` |
| Short text | Shipment Total Quantity |

---

## 2. `ZLOG_CHNGE_TRUCK_VEND_TOP` — In `gty_header_sh`, after `carr_uom`, insert

```abap
         ship_tot_qty TYPE lfimg,  "Shipment Total Quantity
```

---

## 3. `ZLOG_CHNGE_TRUCK_VEND_MOD` — In `lcl_main` DEFINITION, after `convert_qty_unit`, insert

```abap
                  calc_shipment_total_qty,
```

---

## 4. `ZLOG_CHNGE_TRUCK_VEND_MOD` — After `convert_qty_unit` method, insert new method

```abap
  METHOD calc_shipment_total_qty.

    DATA: lv_qty   TYPE lfimg,
          lv_total TYPE lfimg.

    CLEAR gw_header_sh-ship_tot_qty.

    CHECK gw_header_sh-carr_uom IS NOT INITIAL.
    CHECK gt_item_sh[] IS NOT INITIAL.

    LOOP AT gt_item_sh INTO gw_item_sh.
      IF gw_item_sh-lfimg IS INITIAL.
        CONTINUE.
      ENDIF.

      lv_qty = gw_item_sh-lfimg.

      IF gw_item_sh-meins IS NOT INITIAL AND
         gw_item_sh-meins <> gw_header_sh-carr_uom.
        CALL FUNCTION 'UNIT_CONVERSION_SIMPLE'
          EXPORTING
            input    = lv_qty
            unit_in  = gw_item_sh-meins
            unit_out = gw_header_sh-carr_uom
          IMPORTING
            output   = lv_qty
          EXCEPTIONS
            conversion_not_found = 1
            division_by_zero     = 2
            input_invalid        = 3
            output_invalid       = 4
            overflow             = 5
            type_invalid         = 6
            units_missing        = 7
            unit_in_not_found    = 8
            unit_out_not_found   = 9
            OTHERS               = 10.
        IF sy-subrc <> 0.
          CONTINUE.
        ENDIF.
      ENDIF.

      lv_total = lv_total + lv_qty.
    ENDLOOP.

    gw_header_sh-ship_tot_qty = lv_total.

  ENDMETHOD.                    "calc_shipment_total_qty
```

---

## 5. `ZLOG_CHNGE_TRUCK_VEND_MOD` — In `fetch_item_data`, after INCO1 update, before ALV refresh, insert

```abap
    CALL METHOD obj->calc_shipment_total_qty( ).
```

---

## 6. `ZLOG_CHNGE_TRUCK_VEND_MOD` — In `data_changed_finished`, after successful LFIMG validation, insert

```abap
      CALL METHOD obj->calc_shipment_total_qty( ).
```

---

## 7. `ZLOG_CHNGE_TRUCK_VEND` — In `p_rb2` block, after `CHECK gt_item_sh[] IS NOT INITIAL.`, insert

```abap
    CALL METHOD obj->calc_shipment_total_qty( ).
```

---

## 8. `ZLOG_CHNGE_TRUCK_VEND_STATUO01` — In `MODULE status_9005 OUTPUT`, before `CALL METHOD obj->layout_item( ).`, insert

```abap
  CALL METHOD obj->calc_shipment_total_qty( ).
```

---

## 9. `ZLOG_CHNGE_TRUCK_VEND_STATUO01` — In both `LOOP AT SCREEN` blocks inside `status_9005`, insert

```abap
      IF screen-name = 'GW_HEADER_SH-SHIP_TOT_QTY'.
        screen-input = '0'.
      ENDIF.
```

---

## 10. Screen 9005 (SE51) — Add header field

| Attribute | Value |
|-----------|-------|
| Program | `ZLOG_CHNGE_TRUCK_VEND` |
| Screen | `9005` |
| Label | `text-176` → Shipment Total Quantity |
| Field | `GW_HEADER_SH-SHIP_TOT_QTY` |
| Input | Off (output only) |
| Format | `LFIMG` (3 decimals) |
| Placement | After Vehicle Cap. UOM field |

---

## 11. Text element (SE38 → Text Symbols)

| ID | Text |
|----|------|
| `text-176` | Shipment Total Quantity |

---

## Recalculation triggers

- After `ZSCM_GET_REASSIGN_DETAILS` (before Screen 9005)
- Screen 9005 PBO (`status_9005`)
- After delivery include/remove (`fetch_item_data`)
- After ALV delivery quantity edit (`data_changed_finished`)

---

# Vendor Name beside Vendor Code — Screen 9005

**Requirement:** Display **Vendor Name** (`GW_HEADER_SH-NAME1`) on the **same row** as **Vendor Code** (`GW_HEADER_SH-LIFNR`), instead of on a separate line below.

**Note:** Vendor name is already populated on initial load in `cl_cal_qty=>fill_header` (include `LZSCM_GET_OPENORDQTYTOP`) via `LFA1`. No DDIC change is required — `NAME1` already exists on `ZLOG_REASSIGN_HEADER` / `gty_header_sh`.

---

## 12. `ZLOG_CHNGE_TRUCK_VEND_MOD` — In `lcl_main` DEFINITION, after `calc_shipment_total_qty`, insert

```abap
                  update_vendor_name,
```

---

## 13. `ZLOG_CHNGE_TRUCK_VEND_MOD` — After `calc_shipment_total_qty` method, insert new method

```abap
  METHOD update_vendor_name.

    CLEAR gw_header_sh-name1.

    CHECK gw_header_sh-lifnr IS NOT INITIAL.

    SELECT SINGLE name1
      FROM lfa1
      INTO gw_header_sh-name1
      WHERE lifnr = gw_header_sh-lifnr.

  ENDMETHOD.                    "update_vendor_name
```

---

## 14. `ZLOG_CHNGE_TRUCK_VEND_STATUO01` — In `MODULE status_9005 OUTPUT`, before `CALL METHOD obj->layout_item( ).`, insert

```abap
  CALL METHOD obj->update_vendor_name( ).
```

---

## 15. `ZLOG_CHNGE_TRUCK_VEND_STATUO01` — In both `LOOP AT SCREEN` blocks inside `status_9005`, insert

```abap
      IF screen-name = 'GW_HEADER_SH-NAME1'.
        screen-input = '0'.
      ENDIF.
```

---

## 16. `ZLOG_CHNGE_TRUCK_VEND_USER_I01` — Add new PAI module (append at end of include)

```abap
*&---------------------------------------------------------------------*
*&      Module  UPDATE_VENDOR_NAME  INPUT
*&---------------------------------------------------------------------*
MODULE update_vendor_name INPUT.

  CALL METHOD obj->update_vendor_name( ).

ENDMODULE.                 " UPDATE_VENDOR_NAME  INPUT
```

---

## 17. Screen 9005 (SE51) — Layout change for Vendor Code / Vendor Name

**Current layout:** Vendor Name is on a separate row below Vendor Code.

**Target layout:** Vendor Code and Vendor Name on the **same row**.

| Step | Action |
|------|--------|
| 1 | Open SE51 → Program `ZLOG_CHNGE_TRUCK_VEND` → Screen `9005` → Change |
| 2 | **Delete** the standalone Vendor Name row (label + `GW_HEADER_SH-NAME1` field) from its current position below Vendor Code |
| 3 | On the **Vendor Code row**, after the `GW_HEADER_SH-LIFNR` dropdown field, place: |
| | — Label: `Vendor Name` (existing text element, e.g. `text-0xx`) |
| | — Output field: `GW_HEADER_SH-NAME1` |
| 4 | Set `GW_HEADER_SH-NAME1` attributes: **Input = Off**, length ≥ 35 (match `NAME1_GP`) |
| 5 | Adjust column positions so Vendor Code dropdown and Vendor Name display side-by-side without overlap |

**Suggested row layout (middle column area):**

```
Reason Code          [dropdown]
[ ] Truck Failure    [ ] No Truck Failure
Vendor Code  [GW_HEADER_SH-LIFNR ▼]   Vendor Name  [GW_HEADER_SH-NAME1          ]
```

---

## 18. Screen 9005 (SE51) — Flow logic (PAI), attach module to Vendor Code field

In Screen 9005 **Flow Logic → PAI**, ensure `GW_HEADER_SH-LIFNR` triggers vendor name refresh when the user selects a new vendor from the dropdown:

```abap
PROCESS AFTER INPUT.
  ...
  FIELD gw_header_sh-lifnr MODULE update_vendor_name.
  ...
```

> If `FIELD gw_header_sh-lifnr` already exists in the PAI chain (e.g. linked to `check_vendor`), add `CALL METHOD obj->update_vendor_name( ).` as the **first statement** inside that existing module instead of creating a duplicate FIELD entry.

---

## 19. `ZLOG_CHNGE_TRUCK_VEND_USER_I01` — Optional: refresh name in `MODULE check_vendor INPUT`

Add at the **start** of `check_vendor` (before validation), so vendor name is current when SAVE is pressed:

```abap
  CALL METHOD obj->update_vendor_name( ).
```

---

## Vendor name refresh triggers

- Initial load via `ZSCM_GET_REASSIGN_DETAILS` → `fill_header` (existing — no change)
- Screen 9005 PBO (`status_9005`) → `update_vendor_name`
- User changes Vendor Code dropdown → PAI `update_vendor_name`
- Before vendor save validation → `check_vendor` (optional)

