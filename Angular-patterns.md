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
    if (err.status === 400) {
        return throwError(() => new BadRequestError(err.message, err))
    } else if (err.status === 401) {
        return throwError(() => new UnauthorizedError(err.message, err))
    } else if (err.status === 403) {
        return throwError(() => new ForbiddenError(err.message, err))
    } else if (err.status === 404) {
        return throwError(() => new NotFoundError(err.message, err))
    } else if (err.status === 409) {
        return throwError(() => new ConflictError(err.message, err))
    } else if (err.status === 422) {
        return throwError(() => new ValidationError(err.message, err))
    } else if (err.status === 500) {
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


