# Using Criterias

## ICriteria implimentations

* EmptyCriteria - Implimentation is empty criteria. The SQL WHERE-expression inserted expression "1 = 1". Simple access is performed as follows:

> var criteria = ICriteria.Empty.

* OrCriteria - Implimentation for aggregate collection of ICriteria with OR operator.
* AndCriteria - Implimentation for aggregate collection of ICriteria with AND operator.
* EqCriteria - Implimentation test equal value in column and value.
* LtCriteria - Implimentation test value in column less than value.
* GtCriteria - Implimentation test value in column greater than value.
* InCriteria - Implimentation test value in column are included in list of values.
* BetweenCriteria - Implimentation test value in column between values.
* LikeCriteria - Implementation test value in column contains value. Value in SQL-syntax LIKE-expression (using symbol "%" and "\_").
* NotLikeCriteria - Implementation test value in column not contains value. Value in SQL-syntax LIKE-expression (using symbol "%" and "\_").

## Examples

1. Using EmptyCriteria

ICriteria cr = new EmptyCriteria();
// or ICriteria cr = ICriteria.Empty;
FormatedCriteria fCr = cr.Format(0);
Console.WriteLine(fCr.Query);             // "1 = 1"
Console.WriteLine(fCr.Params.Length);     // "0"

2. Using AndCriteria

ICriteria cr = new AndCriteria(new[] { ICriteria.Empty, ICriteria.Empty });
FormatedCriteria fCr = cr.Format(0);
Console.WriteLine(fCr.Query);             // "(1 = 1 AND 1 = 1)"
Console.WriteLine(fCr.Params.Length);     // "0"

3. Using OrCriteria

ICriteria cr = new OrCriteria(new[] { ICriteria.Empty, ICriteria.Empty });
FormatedCriteria fCr = cr.Format(0);
Console.WriteLine(fCr.Query);             // "(1 = 1 OR 1 = 1)"
Console.WriteLine(fCr.Params.Length);     // "0"

4. Using EqCriteria

ICriteria cr = new EqCriteria<string>("customer", "Jhon Smith");
FormatedCriteria fCr = cr.Format(0);
Console.WriteLine(fCr.Query);             // "customer = @p0"
Console.WriteLine(fCr.Params.Length);     // "1"
Console.WriteLine($"Parameter [ Name: \"{fCr.Params[0].ParameterName}\", Type: {fCr.Params[0].DbType}, Value: \"{fCr.Params[0].Value}\" ]");
// Parameter [ Name: "p0", Type: String, Value: "Jhon Smith" ]

5. TODO: Examples for more ICriteria implementation.
