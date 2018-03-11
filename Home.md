Welcome to the osmium-db wiki!
```
(async (DB) => {
	const db = new DB('test', 'test', 'testtest');
	db.processSchema({
		categories: {
			'#'        : {timestamps: false},
			driver     : 'string',
			enabled    : 'boolean',
			hash       : 'string',
			icon       : 'string',
			idx        : 'string',
			name       : 'string',
			subCategory: 'integer',
			url        : 'string',
			'><items'  : {
				art    : 'string',
				colors : 'jsonb',
				driver : 'string',
				enabled: 'boolean',
				hash   : 'string',
				price  : 'integer',
				idx    : 'string',
				name   : 'string',
				size   : 'string',
				text   : 'text'
			}
		}
	});
	console.log('A1');
	await db.sync();
	console.log('A2');

	await db.crud.create('items', {art: 'BLA'});
	console.log('A3');
})(require('../osmium-db'));
```