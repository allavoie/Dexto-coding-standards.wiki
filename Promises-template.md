`<!DOCTYPE html>`
`<html lang="en">`
`<script>`

    `const createPromise = function (name){`
        `const iname = name;`
        `let outerResolve;`
        `let outerReject;`
        `const resolveIt = (val) => {`
            `console.log(`Promise [${iname}] resolved with value=${val}`);`
            `outerResolve(val);`
        `};`
        `const rejectIt = (err) => {`
            `console.log(`Promise [${iname}] rejected with err=${err}`);`
            `outerReject(err);`
        `};`

        `const promise = new Promise((resolve, reject) => {`
            `outerResolve = resolve;`
            `outerReject = reject;`
        `});`
        `console.log(`Promise named [${iname}] created`);`
        `return {`
            `promise,`
            `resolveIt,`
            `rejectIt`
        `};`

    `};`

    `let steps = [];`
    `const step1 = createPromise("step1");`
    `steps.push(step1);`
    `const firstStep = function(){`
        `//return step1.promise.catch((err) => Promise.reject(new Error(err)));`
        `return step1.promise;`
    `}`

    `let stepCounter =2;`
    `const processResult = function(data){`
        `const stepName = "step" + stepCounter;`
        `console.log(`About to use data=[${data}] in Promise named [${stepName}] to be created`);`
        `const step = createPromise(stepName);`
        `steps.push(step);`
        `return step.promise;`
    `}`

    `firstStep()`
        `.then(processResult)`
        `.then(processResult)`
        `.then(processResult)`
        `.then(processResult)`
        `.then(processResult)`
        `.then(processResult)`
        `.then(processResult)`
        `.catch(function(err){`
            `if (err instanceof Error){`
                `console.log(`error ${err} occurred`);`
            `} else {`
                `console.log(`Error with be trown`);`
                `throw err;`
            `}`
        `})`
        `.catch(function(err){`
            `console.log(`This error must also be catched: ${err}`);`
        `});`


    `steps[0].resolveIt("firstVal")`
    `steps[0].promise.then(() => {`
        `steps[1].resolveIt("secondVal");`
        `steps[1].promise.then(() => {`
            `setTimeout(() => {`
                `steps[2].rejectIt(new Error("Error432"));`
            `}, 10);`
        `});`
    `});`


`</script>`
`<head>`
    `<meta charset="UTF-8">`
    `<title>Title</title>`
`</head>`
`<body>`

`</body>`
`</html>`