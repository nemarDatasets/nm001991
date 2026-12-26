# NeuralReport quality checks

Full dataset QC failed. Session 3 contains only zeros (240 s). The detailed timeline report covers sessions 1, 2 and 4 only (489 s).

The initial check loaded all four recordings (729 s). It flagged all ten channels in session 3 as flat. The top level of `summary.json` records that failure.

For the separate timeline check, a temporary copy labeled the joined epochs as discontinuous so the reader could load them. The samples and event onsets were unchanged. The deposited sidecars retain the epoched recording type. The `nonflat_sessions` object and detailed HTML results describe this three-session subset.
