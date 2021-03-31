```javascript...)
{
    entities: { 
        users: { 
            1: { 
                id: 1,  
                email: ash@pokemon.com, 
                full_name: Ash Ketchum 
            }, 
            2: { 
                id: 2, 
                email: profoak@oaklab.com, 
                full_name: Professor Oak 
            }
        }, 
        posts: { 
            1: { 
                id: 1, 
                body: "Im going to be the very best, that no every was!",
                author_id: 1 
            }, 
            13: { 
                id: 13, 
                body: "My dream is to register every pokemon on my pokedex.", 
                author_id: 2
            }
        }, 
        comments: { 
            3:{ 
                id: 3,
                body: "I believe in you, my boy!", 
                author_id: 1, 
                post_id: 1, 
            }, 
            12:{
                id: 12, 
                body: "Will be helping you acheve that goal, Prof. Oak.", 
                post_id: 13
                author_id: 2, 
            } 
        },
        connections: { 
            8: { 
                id: 8, 
                requester_id: 1, 
                requestee_id: 2, 
                status: true
            }
        }, 
        companies: { 
            21: { 
                id: 21; 
                name: "Devon Corp.", 
                industry: "Mining"
            }
            23: { 
                id: 23, 
                name: "Pokemon Center", 
                industry: "Health Care",  
            }
        }
        jobs: {
            14: { 
                id: 14, 
                title: "Nurse"
                description: "Evaluate the health of pokemon that come into the Center.", 
                location: "Pallet Town", 
                hiring_status: true, 
                company_id: 23, 
                applicant_id: 92
            }
        }

    }, 
    session: { 
        currentUser: 4,  
    }, 
    ui: { 
        modalOpen: false 
    }, 
    errors: { 
        userErrors: ["Invalid email or password"],
	postErrors: ["Can not post without content"]
    }
}