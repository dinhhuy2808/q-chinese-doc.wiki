### Insert Affiliation Mass Restriction

- POST /v1/staff/affiliations/mass-restriction

- [**V1 Request Signature**](https://github.com/interspace-obs/gurkha/wiki/Signing-API-Requests) needed

  - Request:
```
{
	"campaignIds": [1,2],  (required)
	"publisherIds": [3,4],  (require publisherIds or siteIds)
	"siteIds": [],  (require publisherIds or siteIds)
	"countryCode": "ID",  (required)
	"includeCampaignIds": true,  (required)
	"restrictionType": "PUBLISHER", (required)
}
```
  - `restrictionType`
```javascript
    PUBLISHER,
    SITE
```

- Response:
```
Status Code: 200 OK
```
```
{
	"campaignIds": [1,2],  
	"publisherIds": [3,4],  
	"siteIds": []
}
```