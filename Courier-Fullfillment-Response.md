{
	"fullfillment_batch_id": "ABCDE",
	"fullfilements": [
		{
			"courier": "eparcel",
			"timestampe": "2018-01-10 12:00:T10+" // not sure
			"fullfillment": [{
				"fullfillment_id": "abcde",
				"manifest_no": "optional"
				"shipment": [{
					"labels": [
					{
						"labels_reference": "orderid",// debateable 
						"label_consignment_no": "",
						"label_article_no": "",
						"label_charge":"",
						"label_consignment_id":""
						"label_attachment":{
							"label_type":"CSV/PDF/EXCEL",
							"base64_content":"XXXXXX",
							"content_hash":"XXXXX" // MD5 hash
						}
					},
					{
					},
					]
				}]
			}				
			],
			"fullfillment": [
				"shipment": [{}]	
			],
		}
	]
}	