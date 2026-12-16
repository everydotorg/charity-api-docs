---
sidebar_position: 100
---

# Changelog

For full details on what's changed, view the
[Github repository](https://github.com/everydotorg/charity-api-docs/commits/main)
for this documentation.

## 2026-12-16

- Add the `/browse` pagination depth limit (`page * take` must not exceed
  1000)
- Document the `/search` maximum query length (60 characters)
- Correct the `/browse` and `/search` `take` max values (200, not 100/50)

## 2026-11-16

- Correct the API key docs: the key is optional for the nonprofit details,
  fundraiser details and fundraiser raised endpoints

## 2026-10-15

- Add the donor `address` field to the Nonprofit Donation and Partner webhook
  payloads
- Correct the Nonprofit Donation webhook `firstName`, `lastName` and `email`
  descriptions for donors who did not share their info

## 2026-06-16

- Renamed nonprofit search page URL from `/nonprofit-search` to `/nonprofits`
- Expanded nonprofit endpoint docs: document all three identifier types (slug, EIN, UUID) with examples; call out EIN format (9 digits, no dashes, no `ein:` prefix)
- Fix browse endpoint curl example (was incorrectly pointing to `/search`)
- Add multi-nonprofit fundraiser documentation to the fundraisers endpoint

## 2024-01-02

- Add pagination information to the response for the /browse endpoint

## 2023-12-12

- Add the `gift` option to supported values for the donate link `method` param.

## 2023-06-06

- Updated cause list with latest causes.

## 2023-05-22

- Add support for the `fundraiserId` field in the disbursements batch file

## 2023-03-22

- Add the `designation` parameter to the donate link documentation

## 2023-02-21

- Initialize changelog
- Create Authentication page with details on private-key authentication
- Create Fundraiser page with `GET` and `POST` endpoints
