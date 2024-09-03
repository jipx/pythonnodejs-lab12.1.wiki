Welcome to the pythonnodejs-lab12.1 wiki!

observe the logic that appears in the attemptCreateReport function, which starts around line 71.

As you can see, the code checks whether the API Gateway URL string has been configured (you configured this in the config.js website file in Task 4). If it has been configured, the function passes the Authorization HTTP header value.

`function attemptCreateReport(ce){`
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


