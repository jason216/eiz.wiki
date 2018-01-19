
  {
	"fullfillment_batch_id": "ABCDE",
	"fullfilements": [{
			"courier": "eparcel",
			"timestampe": "2018-01-10 12:00:T10+" // not sure

			"fullfillment": [
				"fullfillment_id": "abcde",
				"manifest_no": "optional"
				"shipment": [{

						// From
						"from": {
							"name": "John Citizen",
							"business_name": "Company",
							"line1": "1 Main Street",
							"line2": "1 Main Street",
							"line3": "1 Main Street",
							"suburb": "MELBOURNE",
							"state": "VIC",
							"postcode": "3000",
							"phone": "0401234567",
							"email": "john.citizen@citizen.com"
						},
						//To
						"to": {
							"name": "Jane Smith",
							"business_name": "Smith Pty Ltd",
							"line1": "1 Main Street",
							"line2": "1 Main Street",
							"line3": "1 Main Street",
							"suburb": "Sydney",
							"state": "NSW",
							"postcode": "2000",
							"phone": "0412345678",
							"email": "jane.smith@smith.com"
						},
						//RETURN Optional
						"return": {
							"name": "John Citizen",
							"business_name": "Company",
							"line1": "1 Main Street",
							"line2": "1 Main Street",
							"line3": "1 Main Street",
							"suburb": "MELBOURNE",
							"state": "VIC",
							"postcode": "3000",
							"phone": "0401234567",
							"email": "john.citizen@citizen.com"
						},
						// LABELS is  article
						"labels": [{
								"labels_reference": "orderid",// debateable 
								"label_consignment_no": "",
								"label_article_no": "",
								"label_product_id": "T28S",
								"label_service_id": "1",
								"label_package_id": "CTN",
								"length": "10",
								"height": "10",
								"width": "10",
								"weight": "1",
								"authority_to_leave": false,
								"signature_required": true,
								"insurance": true;
								"cover_amount": 1000
								"warehouse_comment": [
									"lines": "lines"
								]
								"deliver_instruction": "instrucation"
							},
						]

					}
				]
			]

		}
	}
`