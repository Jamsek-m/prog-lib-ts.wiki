# Angular patterns

## Route params

For path parameters:

```typescript
export function routeParam<T = string>(paramName: string, route: ActivatedRoute): Observable<T> {
    return route.paramMap.pipe(
        startWith(route.snapshot.paramMap),
        // Optional filter for non-required params:
        filter((paramMap: ParamMap) => paramMap.has(paramName)),
        map((paramMap: ParamMap) => {
            return paramMap.get(paramName) as unknown as T;
        }),
    );
}
```
For query parameters:

```typescript
export function routeQueryParam<T = string>(paramName: string, route: ActivatedRoute): Observable<T> {
    return route.queryParamMap.pipe(
        startWith(route.snapshot.queryParamMap),
        // Optional filter for non-required params:
        filter((paramMap: ParamMap) => paramMap.has(paramName)),
        map((paramMap: ParamMap) => {
            return paramMap.get(paramName) as unknown as T;
        }),
    );
}
```

## HTTP error handling

```typescript
export function mapHttpError(err: HttpErrorResponse) {
    if (err.status === HttpStatus.BAD_REQUEST) {
        return throwError(() => new BadRequestError(err.message, err))
    } else if (err.status === HttpStatus.UNAUTHORIZED) {
        return throwError(() => new UnauthorizedError(err.message, err))
    } else if (err.status === HttpStatus.FORBIDDEN) {
        return throwError(() => new ForbiddenError(err.message, err))
    } else if (err.status === HttpStatus.NOT_FOUND) {
        return throwError(() => new NotFoundError(err.message, err))
    } else if (err.status === HttpStatus.CONFLICT) {
        return throwError(() => new ConflictError(err.message, err))
    } else if (err.status === HttpStatus.VALIDATION_FAILED) {
        return throwError(() => new ValidationError(err.message, err))
    } else if (err.status === HttpStatus.INTERNAL_SERVER_ERROR) {
        return throwError(() => new InternalServerError(err.message, err))
    }
    return throwError(() => new UnknownError(err.message, err));
}

export function catchHttpError() {
    return function <I>(source: Observable<I>): Observable<I> {
        return source.pipe(
            catchError(mapHttpError),
        );
    }
}
```

## Mapping HTTP response to EntityList
```typescript
export function toEntityList<T>() {
    return function (source: Observable<HttpResponse<T[]>>): Observable<EntityList<T>> {
        return source.pipe(
            map((res: HttpResponse<T[]>) => {
                if (res.body !== null) {
                    let totalCount = res.body.length;
                    if (res.headers.has(HttpHeader.X_TOTAL_COUNT)) {
                        // Asserting header is not null is ok, because we check for its presence beforehand.
                        totalCount = parseInt(res.headers.get(HttpHeader.X_TOTAL_COUNT)!, 10);
                    }
                    let limit = undefined;
                    if (res.headers.has(HttpHeader.X_LIMIT)) {
                        limit = parseInt(res.headers.get(HttpHeader.X_LIMIT)!, 10);
                    }
                    let offset = undefined;
                    if (res.headers.has(HttpHeader.X_OFFSET)) {
                        offset = parseInt(res.headers.get(HttpHeader.X_OFFSET)!, 10);
                    }
                    return EntityList.of(res.body, totalCount, limit, offset);
                }
                throw TypeError("Response body is empty! Unable to map to EntityList.");
            }),
        );
    }
}
```

