## Purpose: 
This page provides detailed information about the Web APIs and cloud functions used by the LikeMind app. It includes descriptions of the API endpoints, request methods, request and response formats, and authentication mechanisms.

## API Endpoints
### 1. LikeMind Firebase Storage

#### Base URL:
`https://firebasestorage.googleapis.com/v0/b/like-mind-2iwscr.firebasestorage.app`
#### Endpoint:
`/o/majors.json?alt=media&token=8b32ba06-fd7f-42af-bea5-3e336aa0c115`
&
`/hobbies2.json`

#### Request Method:
`GET`

#### Purpose:
The endpoint retrieves data of a list of majors and hobbies for use in user profile creation

#### Response Format:
* Body (majors):
The API returns a JSON object with various majors. Below is a partial example
`{`
`"majors": [`
`"Accounting",`
`"Africana Studies ",`
`"Animal and Veterinary Science ",`
`"Anthropology ",`
`"Aquaculture and Fisheries Science ",`
`"Art B.F.A.",`
`"Art History ",`
`"Biological Sciences ",`
`"Biology ",`
`"Biomedical Engineering",`
`"Biotechnology ",`
`"Business Analytics and Artificial Intelligence ",`
`"Cell and Molecular Biology ",`
`"Chemical Engineering",`
`"Chemistry  ",`
`"Chinese ",`
`"Chinese Language Flagship Program",`
`"Civil Engineering",`
`"Communication Studies",`
`"Communicative Disorders",`
`"Computer Engineering",`
`"Computer Science ",`
`"Criminology and Criminal Justice ",`
`"Data Science  ",`
`]`
`}`

* Body (hobbies)
The API returns a JSON object with various hobbies. Below is a partial example
`[`
	`{`
		`"title": "3D printing",`
		`"category": "General",`
		`"subCategory": "Indoors"`
	`},`
	`{`
		`"title": "Acrobatics",`
		`"category": "General",`
		`"subCategory": "Indoors"`
	`},`
	`{`
		`"title": "Acting",`
		`"category": "General",`
		`"subCategory": "Indoors"`
	`},`
	`{`
		`"title": "Amateur radio",`
		`"category": "General",`
		`"subCategory": "Indoors"`
	`},`
	`{`
		`"title": "Animation",`
		`"category": "General",`
		`"subCategory": "Indoors"`
	`},`
	`{`
		`"title": "Aquascaping",`
		`"category": "General",`
		`"subCategory": "Indoors"`
	`},`
	`{`
		`"title": "Astrology",`
		`"category": "General",`
		`"subCategory": "Indoors"`
	`},`
	`{`
		`"title": "Astronomy",`
		`"category": "General",`
		`"subCategory": "Indoors"`
	`},`
	`{`
		`"title": "Baking",`
		`"category": "General",`
		`"subCategory": "Indoors"`
	`},`
	`{`
		`"title": "Baton twirling",`
		`"category": "General",`
		`"subCategory": "Indoors"`
	`},`
	`{`
		`"title": "Blogging",`
		`"category": "General",`
		`"subCategory": "Indoors"`
	`},`
`]`

#### Authentication
This API does not require any authentication other than the User-Agent HTTP header, which is necessary to avoid being blocked by the server.

## Request and Response Formats
Details of the expected request and response formats, including headers, parameters, and body content. If JSON is used, then provide the JSON schema.

## Authentication
Description of any authentication mechanisms used (e.g. API keys and how they are managed)