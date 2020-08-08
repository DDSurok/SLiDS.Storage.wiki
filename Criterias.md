# Using Criteria

## ICriteria implimentations

* EmptyCriteria - Implimentation is empty criteria. The SQL WHERE-expression inserted expression "1 = 1". Simple access is performed as follows: var criteria = ICriteria.Empty
* OrCriteria - ... TODO
* AndCriteria - ... TODO
* LtCriteria - ... TODO
* EqCriteria - ... TODO
* GtCriteria - ... TODO
* InCriteria - ... TODO
* BetweenCriteria - ... TODO
* LikeCriteria - ... TODO
* NotLikeCriteria - ... TODO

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

