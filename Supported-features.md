# Standard Features

The ODRL standard allows to define policies that have rules, which can be [permission, obligation, or prohibitition](https://www.w3.org/TR/odrl-model/#policy). Currently, ODRL-lib only supports resolution for **pocilies with permissions** following the [ODRL Vocabulary & Expression 2.2](https://www.w3.org/TR/odrl-vocab/)

[Permissions](https://www.w3.org/TR/odrl-model/#permission) consists on a set of constraints that have [Operators](https://www.w3.org/TR/odrl-vocab/#term-Operator), [Left Operands](https://www.w3.org/TR/odrl-vocab/#term-LeftOperand), and [Right Operands](https://www.w3.org/TR/odrl-vocab/#term-RightOperand); for which the standard specifies a set of instances. Following, a set of tables display which of these instances are supported by the ODRL-lib. 

* The available implemented [Operators](https://www.w3.org/TR/odrl-vocab/#term-Operator) from those specified in the [ODRL Vocabulary & Expression 2.2](https://www.w3.org/TR/odrl-vocab/) are the following:

| Operators | Implementation status | # |
|--|--| -- |
| [eq](https://www.w3.org/TR/odrl-vocab/#term-eq) | supported  | &check; |
| [gt](https://www.w3.org/TR/odrl-vocab/#term-gt)  | supported  | &check; |
| [gteq](https://www.w3.org/TR/odrl-vocab/#term-gteq) | unsupported  | &check; |
| [lt](https://www.w3.org/TR/odrl-vocab/#term-lt)  | supported  | &check; |
| [lteq](https://www.w3.org/TR/odrl-vocab/#term-lteq)  | supported  | &check; |
| [neq](https://www.w3.org/TR/odrl-vocab/#term-neq)  | supported  | &check; |
| [hasPart](https://www.w3.org/TR/odrl-vocab/#term-hasPart) | unsupported  | &cross; |
| [isA](https://www.w3.org/TR/odrl-vocab/#term-isA) | unsupported  | &cross; |
| [isAllOf](https://www.w3.org/TR/odrl-vocab/#term-isAllOf) | unsupported  | &cross; |
| [isAnyOf](https://www.w3.org/TR/odrl-vocab/#term-isAnyOf) | unsupported  | &cross; |
| [isNoneOf](https://www.w3.org/TR/odrl-vocab/#term-isNoneOf) | unsupported  | &cross; |
| [isPartOf](https://www.w3.org/TR/odrl-vocab/#term-isPartOf) | unsupported  | &cross; |

* The available implemented [Left Operands](https://www.w3.org/TR/odrl-vocab/#term-LeftOperand) from those specified in the [ODRL Vocabulary & Expression 2.2](https://www.w3.org/TR/odrl-vocab/) are the following:


| Left Operands | Implementation status | # |
|--|--| -- |
| [absolutePosition](https://www.w3.org/TR/odrl-vocab/#term-absolutePosition) | unsupported | &cross; |
| [absoluteSize](https://www.w3.org/TR/odrl-vocab/#term-absoluteSize) | unsupported | &cross; |
| [absoluteSpatialPosition](https://www.w3.org/TR/odrl-vocab/#term-absoluteSpatialPosition) | unsupported | &cross; |
| [absoluteTemporalPosition](https://www.w3.org/TR/odrl-vocab/#term-absoluteTemporalPosition) | unsupported | &cross; |
| [count](https://www.w3.org/TR/odrl-vocab/#term-count) | unsupported | &cross; |
| [dateTime](https://www.w3.org/TR/odrl-vocab/#term-dateTime) | unsupported | &cross; |
| [delayPeriod](https://www.w3.org/TR/odrl-vocab/#term-delayPeriod) | unsupported | &cross; |
| [deliveryChannel](https://www.w3.org/TR/odrl-vocab/#term-deliveryChannel) | unsupported | &cross; |
| [device](https://www.w3.org/TR/odrl-vocab/#term-device) | unsupported | &cross; |
| [elapsedTime](https://www.w3.org/TR/odrl-vocab/#term-elapsedTime) | unsupported | &cross; |
| [event](https://www.w3.org/TR/odrl-vocab/#term-event) | unsupported | &cross; |
| [fileFormat](https://www.w3.org/TR/odrl-vocab/#term-fileFormat) | unsupported | &cross; |
| [industry](https://www.w3.org/TR/odrl-vocab/#term-industry) | unsupported | &cross; |
| [language](https://www.w3.org/TR/odrl-vocab/#term-language) | unsupported | &cross; |
| [media](https://www.w3.org/TR/odrl-vocab/#term-media) | unsupported | &cross; |
| [meteredTime](https://www.w3.org/TR/odrl-vocab/#term-meteredTime) | unsupported | &cross; |
| [payAmount](https://www.w3.org/TR/odrl-vocab/#term-payAmount) | unsupported | &cross; |
| [percentage](https://www.w3.org/TR/odrl-vocab/#term-percentage) | unsupported | &cross; |
| [product](https://www.w3.org/TR/odrl-vocab/#term-product) | unsupported | &cross; |
| [purpose](https://www.w3.org/TR/odrl-vocab/#term-purpose) | unsupported | &cross; |
| [recipient](https://www.w3.org/TR/odrl-vocab/#term-recipient) | unsupported | &cross; |
| [relativePosition](https://www.w3.org/TR/odrl-vocab/#term-relativePosition) | unsupported | &cross; |
| [relativeSize](https://www.w3.org/TR/odrl-vocab/#term-relativeSize) | unsupported | &cross; |
| [relativeSpatialPosition](https://www.w3.org/TR/odrl-vocab/#term-relativeSpatialPosition) | unsupported | &cross; |
| [relativeTemporalPosition](https://www.w3.org/TR/odrl-vocab/#term-relativeTemporalPosition) | unsupported | &cross; |
| [resolution](https://www.w3.org/TR/odrl-vocab/#term-resolution) | unsupported | &cross; |
| [spatial](https://www.w3.org/TR/odrl-vocab/#term-spatial) | unsupported | &cross; |
| [spatialCoordinates](https://www.w3.org/TR/odrl-vocab/#term-spatialCoordinates) | unsupported | &cross; |
| [system](https://www.w3.org/TR/odrl-vocab/#term-system) | unsupported | &cross; |
| [systemDevice](https://www.w3.org/TR/odrl-vocab/#term-systemDevice) | unsupported | &cross; |
| [timeInterval](https://www.w3.org/TR/odrl-vocab/#term-timeInterval) | unsupported | &cross; |
| [unitOfCount](https://www.w3.org/TR/odrl-vocab/#term-unitOfCount) | unsupported | &cross; |
| [version](https://www.w3.org/TR/odrl-vocab/#term-version) | unsupported | &cross; |
| [virtualLocation](https://www.w3.org/TR/odrl-vocab/#term-virtualLocation) | unsupported | &cross; |


* The available implemented [Right Operands](https://www.w3.org/TR/odrl-vocab/#term-RightOperand) from those specified in the [ODRL Vocabulary & Expression 2.2](https://www.w3.org/TR/odrl-vocab/) are the following:

| Right Operands | Implementation status | # |
|--|--| -- |
| [policyUsage](https://www.w3.org/TR/odrl-vocab/#term-policyUsage) | unsupported  | &cross; |


# Extended Features out of the standard

### Geosparql and spatial

The implementation supports any operator form the GeoSPARQL 1.0 standard [implemented by jena](https://jena.apache.org/documentation/geosparql/index.html) using the prefixes:
   * geof: <http://www.opengis.net/def/function/geosparql/>
   * spatial: <http://jena.apache.org/spatial#>
   * spatialF: <http://jena.apache.org/function/spatial#>

As a supplementary tool for defining points and polygons, we recommend to use [wktmap](https://wktmap.com/)

| Operators | Implementation status | input| output| description | examples |
|--|--|--|--|--|--|
| [geof:sfContains](https://defs.opengis.net/vocprez/object?uri=http://www.opengis.net/def/function/geosparql/sfContains) | tested  |  two geosparql wktLiterals  | boolean value | this function checks whether the leftOperand is contained in the righOperand | [geof:example](https://github.com/oeg-upm/odrl-lib/blob/main/src/test/resources/policies/geosparql-ex2.json) |
[geof:boundary](http://www.opengis.net/def/function/geosparql/boundary) | implemented  | | | | |
[geof:buffer](http://www.opengis.net/def/function/geosparql/buffer)| implemented  | | | | |
[geof:ehContains](http://www.opengis.net/def/function/geosparql/ehContains)| implemented  | | | | |
[geof:convexHull](http://www.opengis.net/def/function/geosparql/convexHull)| implemented  | | | | |
[geof:ehCoveredBy](http://www.opengis.net/def/function/geosparql/ehCoveredBy)| implemented  | | | | |
[geof:ehCovers](http://www.opengis.net/def/function/geosparql/ehCovers)| implemented  | | | | |
[geof:sfCrosses](http://www.opengis.net/def/function/geosparql/sfCrosses)| implemented  | | | | |
[geof:difference](http://www.opengis.net/def/function/geosparql/difference)| implemented  | | | | |
[geof:rcc8dc](http://www.opengis.net/def/function/geosparql/rcc8dc)| implemented  | | | | |
[geof:ehDisjoint](http://www.opengis.net/def/function/geosparql/ehDisjoint)| implemented  | | | | |
[geof:sfDisjoint](http://www.opengis.net/def/function/geosparql/sfDisjoint)| implemented  | | | | |
[geof:distance](http://www.opengis.net/def/function/geosparql/distance)| implemented  | | | | |
[geof:envelope](http://www.opengis.net/def/function/geosparql/envelope)| implemented  | | | | |
[geof:ehEquals](http://www.opengis.net/def/function/geosparql/ehEquals)| implemented  | | | | |
[geof:rcc8eq](http://www.opengis.net/def/function/geosparql/rcc8eq)| implemented  | | | | |
[geof:sfEquals](http://www.opengis.net/def/function/geosparql/sfEquals)| implemented  | | | | |
[geof:rcc8ec](http://www.opengis.net/def/function/geosparql/rcc8ec)| implemented  | | | | |
[geof:getSRID](http://www.opengis.net/def/function/geosparql/getSRID)| implemented  | | | | |
[geof:ehInside](http://www.opengis.net/def/function/geosparql/ehInside)| implemented  | | | | |
[geof:intersection](http://www.opengis.net/def/function/geosparql/intersection)| implemented  | | | | |
[geof:sfIntersects](http://www.opengis.net/def/function/geosparql/sfIntersects)| implemented  | | | | |
[geof:ehMeet](http://www.opengis.net/def/function/geosparql/ehMeet)| implemented  | | | | |
[geof:rcc8ntpp](http://www.opengis.net/def/function/geosparql/rcc8ntpp)| implemented  | | | | |
[geof:rcc8ntppi](http://www.opengis.net/def/function/geosparql/rcc8ntppi)| implemented  | | | | |
[geof:ehOverlap](http://www.opengis.net/def/function/geosparql/ehOverlap)| implemented  | | | | |
[geof:sfOverlaps](http://www.opengis.net/def/function/geosparql/sfOverlaps)| implemented  | | | | |
[geof:rcc8po](http://www.opengis.net/def/function/geosparql/rcc8po)| implemented  | | | | |
[geof:relate](http://www.opengis.net/def/function/geosparql/relate)| implemented  | | | | |
[geof:symDifference](http://www.opengis.net/def/function/geosparql/symDifference)| implemented  | | | | |
[geof:rcc8tpp](http://www.opengis.net/def/function/geosparql/rcc8tpp)| implemented  | | | | |
[geof:rcc8tppi](http://www.opengis.net/def/function/geosparql/rcc8tppi)| implemented  | | | | |
[geof:sfTouches](http://www.opengis.net/def/function/geosparql/sfTouches)| implemented  | | | | |
[geof:union](http://www.opengis.net/def/function/geosparql/union)| implemented  | | | | |
[geof:sfWithin](http://www.opengis.net/def/function/geosparql/sfWithin)| implemented  | | | | |
[geof:asGeoJSON](http://www.opengis.net/def/function/geosparql/asGeoJSON)| implemented  | | | | |
spatialF:convertLatLon | implemented  | | | | |
spatialF:convertLatLonBox | implemented  | | | | |
spatialF:equals | implemented  | | | | |
spatialF:nearby | implemented  | | | | |
spatialF:withinCircle | implemented  | | | | |
spatialF:angle | implemented  | | | | |
spatialF:angleDeg | implemented  | | | | |
spatialF:distance | implemented  | | | | |
spatialF:azimuth | implemented  | | | | |
spatialF:azimuthDeg | implemented  | | | | |
spatialF:greatCircle | implemented  | | | | |
spatialF:greatCircleGeom | implemented  | | | | |
spatialF:transform | implemented  | | | | |
spatialF:transformDatatype | implemented  | | | | |
spatialF:transformSRS | implemented  | | | | |
spatial:equals not supported | implemented  | | | | |
spatial:intersectBox | implemented  | | | | |
spatial:intersectBoxGeom | implemented  | | | | |
spatial:withinBox | implemented  | | | | |
spatial:withinBoxGeom | implemented  | | | | |
spatial:nearby | implemented  | | | | |
spatial:nearbyGeom | implemented  | | | | |
spatial:withinCircle | implemented  | | | | |
spatial:withinCircleGeom | implemented  | | | | |
spatial:north | implemented  | | | | |
spatial:northGeom | implemented  | | | | |
spatial:south | implemented  | | | | |
spatial:southGeom | implemented  | | | | |
spatial:east | implemented  | | | | |
spatial:eastGeom | implemented  | | | | |
spatial:west | implemented  | | | | |
spatial:westGeom | implemented  | | | | |
