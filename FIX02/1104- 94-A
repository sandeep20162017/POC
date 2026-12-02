import sys
import platform
import logging
import pyodbc
import oracledb
from datetime import datetime

# =========================================================
# CONFIG
# =========================================================
#ces_Prd	ces@//ocipr-wersc-scan.ttcociclientsub.ttcocivcn.oraclevcn.com:1521/ces_prd_svc.int.ttc.ca
#CES_TST ORACLE_DSN = "//ocinp-f453r-scan.ttcocidrclients.ttcocidrvcn.oraclevcn.com:1521/ces_upg_svc.int.ttc.ca"
ORACLE_DSN = "//ocipr-wersc-scan.ttcociclientsub.ttcocivcn.oraclevcn.com:1521/ces_prd_svc.int.ttc.ca"
ORACLE_USER = "CES"
ORACLE_PASSWORD = "<ORACLE_PASSWORD>"


SQL_CONN_STR = (
    "DRIVER={ODBC Driver 17 for SQL Server};"
    "SERVER=SQL2022UAT;"
    "DATABASE=CES;"
    "UID=cesuser;"
    "PWD=<SQL_PASSWORD>;"          # note the ';' - it was missing in the sample
    "TrustServerCertificate=Yes;"
)

SQL_SCHEMA = "SBCES"

ESTIMATE_ID = 4851          # VehicleListId to copy
ESTIMATE_TYPE = "BUS"       # LinkType / TypeId used for vehicle estimates

# KitsUsed (OEM kits, feeds VehicleList.OemKitsTotal) - set True to copy it as well
COPY_KITS = False

# Return Oracle NUMBER as Decimal (no float rounding on costs)
oracledb.defaults.fetch_decimals = True


# =========================================================
# TABLE DEFINITIONS (explicit columns - no SELECT *)
#   columns : list of (SqlServerColumn, OracleColumn), same order on both sides
#   IDENTITY columns (EmployeeLabour.Id, ScPartsUsed.Id, NscPartsUsed.Oid) are
#   left out so SQL Server generates them.
# =========================================================

ESTIMATE_TABLES = {
    "VehicleList": {
        "oracle_table": "VEHICLE_LIST",
        "oracle_where": "VEHICLE_LIST_ID = :est_id",
        "sql_where": "VehicleListId = ?",
        "key": "number",                       # bind ESTIMATE_ID as a number
        "columns": [
            ("VehicleListId",        "VEHICLE_LIST_ID"),
            ("VehSeriesCode",        "VEH_SERIES_CODE"),
            ("NumOfVehicles",        "NUM_OF_VEHICLES"),
            ("ProjDesc",             "PROJ_DESC"),
            ("DateEntered",          "DATE_ENTERED"),
            ("EnteredBy",            "ENTERED_BY"),
            ("ModifiedLastBy",       "MODIFIED_LAST_BY"),
            ("ModifiedLastDate",     "MODIFIED_LAST_DATE"),
            ("Make",                 "MAKE"),
            ("Model",                "MODEL"),
            ("[Year]",               "YEAR"),
            ("Engine",               "ENGINE"),
            ("Transmission",         "TRANSMISSION"),
            ("Differential",         "DIFFERENTIAL"),
            ("Sopnumber",            "SOPNUMBER"),
            # ---- estimate totals ----
            ("LabourCost",           "LABOUR_COST"),
            ("LabourOverheadAmount", "LABOUR_OVERHEAD_AMOUNT"),
            ("LabourBenefits",       "LABOUR_BENEFITS"),
            ("LabourFringe",         "LABOUR_FRINGE"),
            ("LabourTotal",          "LABOUR_TOTAL"),
            ("MaterialsTotal",       "MATERIALS_TOTAL"),
            ("TotalBusEstimateCost", "TOTAL_BUS_ESTIMATE_COST"),
            ("TotalTax",             "TOTAL_TAX"),
            ("TotalCostTax",         "TOTAL_COST_TAX"),
            ("OemKitsTotal",         "OEM_KITS_TOTAL"),
        ],
    },

    # Labour details
    "EmployeeLabour": {
        "oracle_table": "EMPLOYEE_LABOUR",
        "oracle_where": "LINK_NUMBER = :est_id AND TYPEID = :est_type",
        "sql_where": "LinkNumber = ? AND TypeId = ?",
        "key": "text+type",
        "columns": [
            ("LabourDefn",     "LABOUR_DEFN"),
            ("DateEntered",    "DATE_ENTERED"),
            ("LinkNumber",     "LINK_NUMBER"),
            ("TypeId",         "TYPEID"),
            ("CostCentre",     "COSTCENTRE"),
            ("Task",           "TASK"),
            ("LabourType",     "LABOUR_TYPE"),
            ("[Usage]",        "USAGE"),
            ("HrsReqd",        "HRS_REQD"),
            ("AdjHrs",         "ADJ_HRS"),
            ("DateRevised",    "DATE_REVISED"),
            ("TimeAddition",   "TIME_ADDITION"),
            ("RebuiltPartNum", "REBUILT_PART_NUM"),
            ("LastModifiedBy", "LAST_MODIFIED_BY"),
        ],
    },

    # Stock coded parts (REBUILT_PART = 'N') + rebuilt parts (REBUILT_PART = 'Y')
    "ScPartsUsed": {
        "oracle_table": "SC_PARTS_USED",
        "oracle_where": "LINK_CODE = :est_id AND LINK_TYPE = :est_type",
        "sql_where": "LinkCode = ? AND LinkType = ?",
        "key": "text+type",
        "columns": [
            ("MmsStockCode",     "MMS_STOCK_CODE"),
            ("DateEntered",      "DATE_ENTERED"),
            ("RebPartCost",      "REB_PART_COST"),
            ("EnteredBy",        "USER_ENTERED"),
            ("MmsCost",          "MMS_COST"),
            ("OemCost",          "OEM_COST"),
            ("LastModifiedBy",   "LAST_MODIFIED_BY"),
            ("LastModifiedDate", "LAST_MODIFIED_DATE"),
            ("MmsRebuiltCode",   "MMS_REBUILT_CODE"),
            ("CostCentre",       "COST_CENTRE"),
            ("QtyReqd",          "QTY_REQD"),
            ("PercentUsage",     "PERCENT_USAGE"),
            ("LinkCode",         "LINK_CODE"),
            ("RebuiltPart",      "REBUILT_PART"),
            ("LinkType",         "LINK_TYPE"),
            ("CoreCost",         "CORECOST"),
        ],
    },

    # Non stock coded parts
    "NscPartsUsed": {
        "oracle_table": "NSC_PARTS_USED",
        "oracle_where": "LINK_CODE = :est_id AND LINK_TYPE = :est_type",
        "sql_where": "LinkCode = ? AND LinkType = ?",
        "key": "text+type",
        "columns": [
            ("OrigSuppNum",      "ORIG_SUPP_NUM"),
            ("OrigSupplierName", "ORIG_SUPPLIER_NAME"),
            ("CostCentre",       "COST_CENTRE"),
            ("QtyReqd",          "QTY_REQD"),
            ("PercentUsage",     "PERCENT_USAGE"),
            ("DateEntered",      "DATE_ENTERED"),
            ("EnteredBy",        "ENTERED_BY"),
            ("LastModifiedBy",   "LAST_MODIFIED_BY"),
            ("LastModifiedDate", "LAST_MODIFIED_DATE"),
            ("LinkCode",         "LINK_CODE"),
            ("Cost",             "COST"),
            ("LinkType",         "LINK_TYPE"),
            ("CoreCost",         "CORECOST"),
            ("Id",               "ID"),
        ],
    },

    # OEM kits (only when COPY_KITS = True)
    "KitsUsed": {
        "oracle_table": "KITS_USED",
        "oracle_where": "LINK_CODE = :est_id",
        "sql_where": "LinkCode = ?",
        "key": "text",
        "columns": [
            ("PartNumber",       "PART_NUMBER"),
            ("DateEntered",      "DATE_ENTERED"),
            ("EnteredBy",        "USER_ENTERED"),
            ("LastModifiedBy",   "LAST_MODIFIED_BY"),
            ("LastModifiedDate", "LAST_MODIFIED_DATE"),
            ("CostCentre",       "COST_CENTRE"),
            ("LinkCode",         "LINK_CODE"),
        ],
    },
}

TABLES = ["VehicleList", "EmployeeLabour", "ScPartsUsed", "NscPartsUsed"]
if COPY_KITS:
    TABLES.append("KitsUsed")

DELETE_ORDER = list(reversed(TABLES))   # details first, header last
INSERT_ORDER = TABLES                   # header first, then details


# =========================================================
# LOGGING
# =========================================================

def setup_logging():
    logger = logging.getLogger("migration")
    logger.setLevel(logging.INFO)

    handler = logging.FileHandler(f"copy_estimate_{ESTIMATE_ID}.log", mode="a", encoding="utf-8")
    console = logging.StreamHandler(sys.stdout)

    fmt = logging.Formatter("%(asctime)s [%(levelname)s] %(message)s")
    handler.setFormatter(fmt)
    console.setFormatter(fmt)

    logger.addHandler(handler)
    logger.addHandler(console)
    return logger

logger = setup_logging()


# =========================================================
# CONNECTIONS
# =========================================================

def get_oracle_conn():
    return oracledb.connect(
        user=ORACLE_USER,
        password=ORACLE_PASSWORD,
        dsn=ORACLE_DSN
    )

def get_sql_conn():
    # autocommit off: the whole estimate is one transaction (all or nothing)
    conn = pyodbc.connect(SQL_CONN_STR, timeout=10, autocommit=False)
    cur = conn.cursor()
    cur.execute("SET ANSI_WARNINGS OFF;")
    # No ALTER TABLE ... NOCHECK here: only rows of this one estimate are touched,
    # table definitions/constraints are left as they are.
    cur.close()
    return conn


# =========================================================
# BIND HELPERS
# =========================================================

def oracle_binds(table_def):
    key = table_def["key"]
    if key == "number":
        return {"est_id": ESTIMATE_ID}
    if key == "text":
        return {"est_id": str(ESTIMATE_ID)}
    return {"est_id": str(ESTIMATE_ID), "est_type": ESTIMATE_TYPE}


def sql_params(table_def):
    key = table_def["key"]
    if key == "number":
        return (ESTIMATE_ID,)
    if key == "text":
        return (str(ESTIMATE_ID),)
    return (str(ESTIMATE_ID), ESTIMATE_TYPE)


# =========================================================
# SQL COLUMN LENGTHS (by column name, matches explicit column order)
# =========================================================

def get_sql_column_lengths(sql_conn, table, sql_columns):
    cur = sql_conn.cursor()
    cur.execute("""
        SELECT COLUMN_NAME, CHARACTER_MAXIMUM_LENGTH
        FROM INFORMATION_SCHEMA.COLUMNS
        WHERE TABLE_SCHEMA = ?
          AND TABLE_NAME = ?
    """, (SQL_SCHEMA, table))
    lengths = {name.lower(): maxlen for (name, maxlen) in cur.fetchall()}
    cur.close()
    # -1 = (n)varchar(max) -> no limit
    return [
        None if lengths.get(c.strip("[]").lower()) in (None, -1) else lengths[c.strip("[]").lower()]
        for c in sql_columns
    ]


# =========================================================
# CORE HELPERS
# =========================================================

def delete_sql_estimate_rows(sql_conn, table):
    """Deletes ONLY the rows that belong to this estimate (no commit here)."""
    table_def = ESTIMATE_TABLES[table]
    full = f"{SQL_SCHEMA}.{table}"
    cur = sql_conn.cursor()
    try:
        cur.execute(f"DELETE FROM {full} WHERE {table_def['sql_where']}", sql_params(table_def))
        logger.info(f"Deleted {cur.rowcount} existing rows for estimate {ESTIMATE_ID} from {full}")
    finally:
        cur.close()


def truncate_row_to_sql_lengths(row, col_lengths):
    new_row = []
    for idx, value in enumerate(row):
        maxlen = col_lengths[idx]

        if maxlen is None or value is None:
            new_row.append(value)
            continue

        if isinstance(value, str) and len(value) > maxlen:
            logger.warning(
                f"Truncating value '{value}' to length {maxlen}"
            )
            new_row.append(value[:maxlen])
        else:
            new_row.append(value)

    return tuple(new_row)


def insert_sql_rows(sql_conn, table, rows, explicit_columns):
    """Inserts rows (no commit here). Returns number of failed rows."""
    full = f"{SQL_SCHEMA}.{table}"

    if not rows:
        logger.info(f"No rows to insert into {full}")
        return 0

    col_lengths = get_sql_column_lengths(sql_conn, table, explicit_columns)

    col_list = ", ".join(explicit_columns)
    placeholders = ", ".join(["?"] * len(explicit_columns))
    sql = f"INSERT INTO {full} ({col_list}) VALUES ({placeholders})"

    logger.info(f"Inserting {len(rows)} rows into {full}")

    cur = sql_conn.cursor()
    cur.fast_executemany = False

    success = 0
    fail = 0

    for idx, row in enumerate(rows):
        try:
            safe_row = truncate_row_to_sql_lengths(row, col_lengths)
            cur.execute(sql, safe_row)
            success += 1
        except Exception as e:
            fail += 1
            logger.error(
                f"Row {idx} failed for {full}: {e} | RowData={row}"
            )

    cur.close()
    logger.info(
        f"Completed insert for {full}: {success} succeeded, {fail} failed."
    )
    return fail


# =========================================================
# FETCH FROM ORACLE (explicit columns)
# =========================================================

def fetch_oracle_rows(oracle_conn, table):
    table_def = ESTIMATE_TABLES[table]
    oracle_table = table_def["oracle_table"]
    oracle_cols = ", ".join(oc for (_, oc) in table_def["columns"])

    sql = f"SELECT {oracle_cols} FROM {oracle_table} WHERE {table_def['oracle_where']}"
    logger.info(f"Fetching Oracle rows: {sql}")

    cur = oracle_conn.cursor()
    cur.execute(sql, oracle_binds(table_def))
    rows = cur.fetchall()
    cur.close()

    logger.info(f"Fetched {len(rows)} rows from {oracle_table}")
    return rows


def build_vehiclelist_rows(oracle_rows):
    """SQL VehicleList has NOT NULL columns - default them if Oracle has NULLs."""
    cols = [sc for (sc, _) in ESTIMATE_TABLES["VehicleList"]["columns"]]
    defaults = {
        "VehSeriesCode": "", "NumOfVehicles": "", "ProjDesc": "",
        "EnteredBy": "", "ModifiedLastBy": "",
        "DateEntered": datetime.now(), "ModifiedLastDate": datetime.now(),
    }
    out = []
    for r in oracle_rows:
        row = list(r)
        for i, c in enumerate(cols):
            if row[i] is None and c in defaults:
                row[i] = defaults[c]
        out.append(tuple(row))
    return out


# =========================================================
# VERIFY
# =========================================================

def count_oracle(oracle_conn, table):
    table_def = ESTIMATE_TABLES[table]
    cur = oracle_conn.cursor()
    cur.execute(f"SELECT COUNT(*) FROM {table_def['oracle_table']} WHERE {table_def['oracle_where']}",
                oracle_binds(table_def))
    n = cur.fetchone()[0]
    cur.close()
    return n


def count_sql(sql_conn, table):
    table_def = ESTIMATE_TABLES[table]
    cur = sql_conn.cursor()
    cur.execute(f"SELECT COUNT(*) FROM {SQL_SCHEMA}.{table} WHERE {table_def['sql_where']}",
                sql_params(table_def))
    n = cur.fetchone()[0]
    cur.close()
    return n


def verify(oracle_conn, sql_conn):
    logger.info("=== VERIFY (Oracle vs SQL Server row counts) ===")
    ok = True
    for table in INSERT_ORDER:
        o = count_oracle(oracle_conn, table)
        s = count_sql(sql_conn, table)
        status = "OK" if o == s else "MISMATCH"
        if o != s:
            ok = False
        logger.info(f"{table:<15} Oracle={o:<5} SQL={s:<5} {status}")

    # Stock coded vs rebuilt split
    cur = sql_conn.cursor()
    cur.execute(f"""
        SELECT ISNULL(RebuiltPart, 'N'), COUNT(*)
        FROM {SQL_SCHEMA}.ScPartsUsed
        WHERE LinkCode = ? AND LinkType = ?
        GROUP BY ISNULL(RebuiltPart, 'N')
    """, (str(ESTIMATE_ID), ESTIMATE_TYPE))
    for flag, n in cur.fetchall():
        label = "Rebuilt parts" if flag == "Y" else "Stock coded parts"
        logger.info(f"  ScPartsUsed -> {label}: {n}")

    # Totals
    cur.execute(f"""
        SELECT LabourTotal, MaterialsTotal, OemKitsTotal, TotalBusEstimateCost, TotalTax, TotalCostTax
        FROM {SQL_SCHEMA}.VehicleList WHERE VehicleListId = ?
    """, (ESTIMATE_ID,))
    t = cur.fetchone()
    if t:
        logger.info(f"  Totals: LabourTotal={t[0]} MaterialsTotal={t[1]} OemKitsTotal={t[2]} "
                    f"TotalBusEstimateCost={t[3]} TotalTax={t[4]} TotalCostTax={t[5]}")
    cur.close()
    return ok


# =========================================================
# MAIN
# =========================================================

def main():
    logger.info(f"=== COPY VEHICLE ESTIMATE {ESTIMATE_ID} START ===")
    logger.info(f"Python: {sys.version}")
    logger.info(f"Arch: {platform.architecture()}")
    logger.info(f"Tables: {INSERT_ORDER}")

    oracle_conn = get_oracle_conn()
    sql_conn = get_sql_conn()

    try:
        # ---- 1. read everything from Oracle first ----
        logger.info("=== FETCH PHASE (Oracle) ===")
        data = {}
        for table in INSERT_ORDER:
            data[table] = fetch_oracle_rows(oracle_conn, table)

        if not data["VehicleList"]:
            logger.error(f"Estimate {ESTIMATE_ID} not found in Oracle VEHICLE_LIST. Nothing copied.")
            return

        data["VehicleList"] = build_vehiclelist_rows(data["VehicleList"])

        # ---- 2. delete this estimate's rows in SQL Server ----
        logger.info("=== DELETE PHASE (this estimate only) ===")
        for table in DELETE_ORDER:
            delete_sql_estimate_rows(sql_conn, table)

        # ---- 3. insert ----
        logger.info("=== INSERT PHASE ===")
        total_fail = 0
        for table in INSERT_ORDER:
            sql_cols = [sc for (sc, _) in ESTIMATE_TABLES[table]["columns"]]
            total_fail += insert_sql_rows(sql_conn, table, data[table], explicit_columns=sql_cols)

        # ---- 4. commit only if every row went in ----
        if total_fail:
            sql_conn.rollback()
            logger.error(f"{total_fail} row(s) failed - ROLLED BACK, SQL Server unchanged.")
            return

        sql_conn.commit()
        logger.info("Committed.")

        verify(oracle_conn, sql_conn)

    except Exception as e:
        sql_conn.rollback()
        logger.exception(f"Copy failed - ROLLED BACK, SQL Server unchanged: {e}")
        raise
    finally:
        oracle_conn.close()
        sql_conn.close()

    logger.info(f"=== COPY VEHICLE ESTIMATE {ESTIMATE_ID} COMPLETE ===")


if __name__ == "__main__":
    main()
