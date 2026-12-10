# SupplyChainer – README

## 1. Execution Environment

The `supplychainer.ipynb` notebook was developed and executed on the NYU Dataproc cluster using Apache Spark 3.5, YARN, and HDFS.

The project involves collecting, processing, and analyzing a large number of SEC filings to identify supply chain relationships between companies. Spark is utilized for computationally intensive operations, including filing extraction, company name matching, and data quality validation. HDFS is used to store downloaded filings, intermediate results, checkpoints, and the resulting database tables.

## 2. Instructions to Reproduce the Results

To reproduce the results from scratch:

1. Access the NYU Dataproc cluster.
2. Upload and open the `supplychainer.ipynb` notebook.
3. Select **Run All** to execute the notebook sequentially.
4. Once execution is complete, navigate to the generated `supplychainer_db/` directory to access the results.

The notebook automatically saves intermediate results and checkpoints to HDFS under:

`/user/<NetID>/supplychainer/`

If execution is interrupted, the notebook can be rerun and reuse previously completed work, reducing unnecessary computation and repeated data collection.

## 3. Execution Time and Grading Recommendation

Due to the scale of this project, executing the entire notebook from scratch is computationally expensive and time-consuming. The pipeline involves downloading and extracting information from approximately 44,000 SEC filings, as well as retrieving supplementary information from external data sources.

Furthermore, external APIs impose request rate limits, which restrict the speed at which data can be collected. A complete execution without previously cached data may take most of a day. Additional runs may also be necessary to complete all GLEIF company lookups.

**For grading purposes, we recommend that the grader review the existing cell outputs in the submitted Jupyter notebook rather than rerunning the entire notebook.** The notebook contains the outputs of the previously executed pipeline, allowing the grader to examine the intermediate processing steps and results without repeating the time-consuming data collection process.

We also recommend referring to the accompanying `supplychainer_db.xlsx` file, which contains the resulting database tables in a more accessible format.

## 4. Output Files

Upon successful execution, the pipeline generates the following output formats:

- **Excel (.xlsx):** A workbook containing the resulting database tables.
- **CSV (.csv):** Individual files for each populated database table.
- **SQLite (.db):** A relational database containing the extracted and processed data.
- **Parquet:** Database tables stored on HDFS for distributed processing and analysis.

The primary file recommended for reviewing the results is `supplychainer_db.xlsx`.

## 5. Reproducibility Considerations

The project retrieves data directly from external sources, including SEC EDGAR, UN Comtrade, and GLEIF. Since these sources are periodically updated, future executions may produce slightly different results depending on the availability of new filings, updated records, and API responses.

The submitted notebook outputs and Excel workbook should therefore serve as the reference for the results presented in this project submission.
