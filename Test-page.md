Closest Provider Distance (KM) =
VAR MemberLat = Members[Latitude]
VAR MemberLon = Members[Longitude]

RETURN
MINX(
    Providers,
    VAR ProviderLat = Providers[Latitude]
    VAR ProviderLon = Providers[Longitude]
    VAR EarthRadius = 6371  -- km
    VAR dLat = RADIANS(ProviderLat - MemberLat)
    VAR dLon = RADIANS(ProviderLon - MemberLon)

    VAR a =
        SIN(dLat / 2) * SIN(dLat / 2) +
        COS(RADIANS(MemberLat)) *
        COS(RADIANS(ProviderLat)) *
        SIN(dLon / 2) * SIN(dLon / 2)

    VAR c = 2 * ATAN2(SQRT(a), SQRT(1 - a))
    RETURN EarthRadius * c
)



———-

Closest Provider Name =
VAR MemberLat = Members[Latitude]
VAR MemberLon = Members[Longitude]

VAR ClosestProvider =
    TOPN(
        1,
        ADDCOLUMNS(
            Providers,
            "Distance",
            VAR dLat = RADIANS(Providers[Latitude] - MemberLat)
            VAR dLon = RADIANS(Providers[Longitude] - MemberLon)
            VAR a =
                SIN(dLat / 2) * SIN(dLat / 2) +
                COS(RADIANS(MemberLat)) *
                COS(RADIANS(Providers[Latitude])) *
                SIN(dLon / 2) * SIN(dLon / 2)
            VAR c = 2 * ATAN2(SQRT(a), SQRT(1 - a))
            RETURN 6371 * c
        ),
        [Distance],
        ASC
    )

RETURN
MAXX(ClosestProvider, Providers[ProviderName])


————

Closest Provider Name =
VAR MemberLat = Members[Latitude]
VAR MemberLon = Members[Longitude]

VAR ClosestProvider =
    TOPN (
        1,
        ADDCOLUMNS (
            Providers,
            "Distance",
            VAR Lat1 = RADIANS ( MemberLat )
            VAR Lon1 = RADIANS ( MemberLon )
            VAR Lat2 = RADIANS ( Providers[Latitude] )
            VAR Lon2 = RADIANS ( Providers[Longitude] )

            VAR dLat = Lat2 - Lat1
            VAR dLon = Lon2 - Lon1

            VAR a =
                SIN ( dLat / 2 ) * SIN ( dLat / 2 ) +
                COS ( Lat1 ) * COS ( Lat2 ) *
                SIN ( dLon / 2 ) * SIN ( dLon / 2 )

            VAR c = 2 * ASIN ( SQRT ( a ) )
            RETURN 3959 * c   -- distance in MILES
        ),
        [Distance],
        ASC
    )

RETURN
MAXX ( ClosestProvider, Providers[ProviderName] )

———-

Closest Provider Distance (Miles) =
VAR MemberLat = Members[Latitude]
VAR MemberLon = Members[Longitude]

RETURN
MINX (
    Providers,
    VAR Lat1 = RADIANS ( MemberLat )
    VAR Lon1 = RADIANS ( MemberLon )
    VAR Lat2 = RADIANS ( Providers[Latitude] )
    VAR Lon2 = RADIANS ( Providers[Longitude] )

    VAR dLat = Lat2 - Lat1
    VAR dLon = Lon2 - Lon1

    VAR a =
        SIN ( dLat / 2 ) * SIN ( dLat / 2 ) +
        COS ( Lat1 ) * COS ( Lat2 ) *
        SIN ( dLon / 2 ) * SIN ( dLon / 2 )

    VAR c = 2 * ASIN ( SQRT ( a ) )
    RETURN 3959 * c
)

—-

Closest Nuffield Provider Distance (Miles) =
VAR MemberLat = Members[Latitude]
VAR MemberLon = Members[Longitude]

VAR FilteredProviders =
    FILTER (
        Providers,
        CONTAINSSTRING ( Providers[ProviderName], "Nuffield" )
    )

RETURN
IF (
    COUNTROWS ( FilteredProviders ) = 0,
    BLANK (),
    MINX (
        FilteredProviders,
        VAR Lat1 = RADIANS ( MemberLat )
        VAR Lon1 = RADIANS ( MemberLon )
        VAR Lat2 = RADIANS ( Providers[Latitude] )
        VAR Lon2 = RADIANS ( Providers[Longitude] )

        VAR dLat = Lat2 - Lat1
        VAR dLon = Lon2 - Lon1

        VAR a =
            SIN ( dLat / 2 ) * SIN ( dLat / 2 ) +
            COS ( Lat1 ) * COS ( Lat2 ) *
            SIN ( dLon / 2 ) * SIN ( dLon / 2 )

        VAR c = 2 * ASIN ( SQRT ( a ) )
        RETURN 3959 * c
    )
)

