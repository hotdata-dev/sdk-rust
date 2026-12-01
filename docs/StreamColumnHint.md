# StreamColumnHint

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**indexed** | Option<**bool**> | Whether the column has a text index, which makes `has_tokens` searches on it faster. By default a stream indexes one column: its `large_text` column with the most text in the first request. `true` indexes this column as well, and makes it `large_text`, so its type must be `string` and its role cannot be `normal`. `false` keeps this column out of the index, and the default then picks the largest `large_text` column that is not set to `false`. A stream indexes at most 4 columns, unless configured otherwise: a request that sets `true` on more is refused, and the default column is added only while there is room. Each indexed column adds to the work and storage of ingest. When omitted, the default applies. | [optional]
**name** | **String** | Row field the column holds. | 
**role** | Option<**String**> | `large_text` or `normal`. A `large_text` column is stored separately, so queries that do not use it do not read it. When omitted, the first request decides it. | [optional]
**r#type** | Option<**String**> | Column type: `string`, `int64`, `float64`, `boolean`, `timestamp(ns)`, `timestamp(us)`, `timestamp(ms)`, `timestamp(s)`, `list<T>` or `map<T>`. When omitted, the first request decides it. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


