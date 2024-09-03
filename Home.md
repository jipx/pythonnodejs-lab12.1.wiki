Welcome to the pythonnodejs-lab12.1 wiki!

observe the logic that appears in the attemptCreateReport function, which starts around line 71.

As you can see, the code checks whether the API Gateway URL string has been configured (you configured this in the config.js website file in Task 4). If it has been configured, the function passes the Authorization HTTP header value.

`function attemptCreateReport(ce){`
		`if(window.COFFEE_CONFIG.API_GW_BASE_URL_STR === null){`
			`showProblem("I have no POST API to call!");`
			`return;`
		`}`
		`//have to be logge din `
		`var token_str_or_null = localStorage.getItem("bearer_str");`

		`if(token_str_or_null === null){`
			`return showProblem("You need to be logged in to create a report");`
		`}`
		
		`// showWorking();`
		`//construct bearer token  in the headerTODO`
		`//use $.ajax to get error handling too`
		`$.ajax({`
			`url: window.COFFEE_CONFIG.API_GW_BASE_URL_STR + "/" + "create_report",`
			`method: "POST",`
			`data: {},`
			`headers: {`
				`"Authorization": "Bearer " + token_str_or_null`
			`},`
			`error: handleReportCreationError,`
			`success: handleReportCreationSuccess`
		`});`
	`}`

	`function handleReportCreationSuccess(response){`
		`console.info(response); `
			`//shoudl have message str (ok)`
		`if(response.message_str){`
			`showProblem(response.message_str);`
		`}else{`
			`if(response.executionArn){`
				`showProblem("Report is being generated, please check your email");`
			`}else{`
				`showProblem(JSON.parse(response).message_str);`
			`}`
		`}`
	`}`