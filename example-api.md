```typescript


const config = defineFlag({
	name: 'config',
	alias: 'c',
	description : 'base config',
	required: false,
	default: './someValue.config.js',
	validate(){},
})


const prompt = definePrompt({
	text: '',
	multi: false,
	options: [
		{name: 'myOption', description: 'its and options'},
	],
	action(options){
		// do something based on the options

		return 'something'
	}
})

const run = defineCommand({
	name: 'run',
	flags: [flag],
	subcommands: {},
	prompt,
	action({arguments, flags}){	
		if(this.continuePrompt('some description for prompt', 'yno', 'y') === 'y') {
			// do stuff
		} else {
			this.exit()
		}
	},
})


const rootAction = defineAction(({arguments, flags})=>{

})

export default defineCommand({
	flags: {
		config
	},
	subcommands: { run },
	before(){},
	action: rootAction,
	after(){}
})



``` 