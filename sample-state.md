 	entities:{
	  collections: {
	    1: {
		id: 1, 
		title: "My collection", 
		boards: [1,2], 
		members: [1]
		}
	    },
	  boards: {
	    1: {
		id: 1, 
		title: 
		"My board 1", 
		order: 0, 
		columns: [1,2]
		}
	    },
	  boardColumns: {
	    1: {
		id: 1
		order: 0
		title: "In progress" 
		cards: [1, 2]
		},
	    2: {
		id: 2, 
		title: "Complete", 
		order: 1, 
		cards: [3]
		}
	    },

	  cards: {
	    1: {
		id: 1, 
		title: "Task 1", 
		order: 0, 
		archived: false,
		description: "Task 1 details go here",
		due_date: "2019-10-20",
		tags: [1]
		comments: [1,2]
		},
	    2: {
		id: 2, 
		title: "Task 2", 
		order: 1, 
		archived: false,
		description: "Task 2 details go here",
		due_date: "2019-10-22",
		tags: []
		comments: []
		},
	    3: {	
		id: 3, 
		title: "Task 3", 
		order: 0, 
		archived: false,
		description: "Task 3 details go here",
		due_date: "2019-10-16",
		tags: [2]
		comments: []
		}
	    },
	  comments: {
	    1: {
		id: 1, 
		author_id: 1, 
		body: "Hello!", 
		updated_at: "2019-10-20T23:45:20.196Z", 
		author: "john_smith"
	       },
	    2: {
		id: 2, 
		author_id: 1, 
		body: "Good job!", 
		updated_at: "2019-10-21T23:45:20.196Z", 
		author: "john_smith"
	       },
	    },
	  tags: {
	    1: {
		id: 1, 
		name: "IT", 
		color: "red", 
		card_id: 1
	       },
	    2: {
		id: 2, 
		name: "Admin", 
		color: "#beced0", 
		card_id: 1
		},
	    },

	  users: {
	    1: {
		id: 1
		username: "john_smith"
		},
	    }
	 },

	errors: {
	  collections: [],
	  session: []
	 },
	session: {
	  userId: 1
	 },
	ui: {
	  forms: {
	    boards: {form: false, id: null}
	    cards: {form: false, id: null, bcId: null}
	    collections: {active: false}
	    },
	  loader: {
	    loading: false
	    },
	  search: {
	    param: undefined
	    query: undefined
	    }