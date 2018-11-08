    {
      entities: {
        team: {
          1: {
             id: 1, 
             name: 'Order of Phoenix',
             membersId: [1, 2, 3, 4, 5, 9],
          },
          2: {
             id: 2, 
             name: 'Death Eaters',
             membersId: [5, 6, 7, 8], 
          }
        }, 
        projects: {
           1: {
              id: 1, 
              name: 'Find Horcruxes', 
              layout: 'columns',
              teamId: 1,
              projectCreatorId: 4, 
              taskIds: [1, 2, 3]
           }, 
           2: {
              id: 2, 
              name: 'Pack for the hunt', 
              layout: 'list', 
              teamId: 1, 
              projectCreatorId: 2,
              taskIds: [4, 5]
           }
           3: {
              id: 3, 
              name: 'Take over the ministry', 
              layout: 'columns', 
              teamId: 2, 
              projectCreatorId: 6,
              taskIds: [6, 7, 8]
           }
        }, 
        tasks: {
           1: { 
              id: 1, 
              title: 'find cup', 
              body: 'Get it from Bellatrix's vault', 
              authorId: 1, 
              assigneeId: 2, 
              due_date: (don't know how to format this), 
           }, 
           2: { 
              id: 2, 
              title: 'find locket', 
              body: 'Get it from the toad', 
              authorId: 1, 
              assigneeId: 3, 
              due_date: (don't know how to format this), 
           },
           3: { 
              id: 3, 
              title: 'kill snake', 
              body: 'Slayyyyyyy', 
              authorId: 1, 
              assigneeId: 9, 
              due_date: (don't know how to format this), 
           }, 
           4: { 
              id: 4, 
              title: 'Pack!', 
              body: 'Put everything in my super cool bag I charmed with an undetectable-extension 
              charm', 
              authorId: 2, 
              assigneeId: 1, 
              due_date: (don't know how to format this), 
           }
           5: { 
              id: 5, 
              title: 'Pack!', 
              body: 'Put everything in my super cool bag I charmed with an undetectable-extension 
              charm', 
              authorId: 2, 
              assigneeId: 3, 
              due_date: (don't know how to format this), 
           }, 
           6: { 
              id: 6, 
              title: 'Infiltrate the ministry', 
              body: 'Sneaky sneaky sneaky', 
              authorId: 6, 
              assigneeId: 8, 
              due_date: (don't know how to format this), 
           },
           7: { 
              id: 7, 
              title: 'muggle registery', 
              body: 'round the muggles up! They stole magic', 
              authorId: 6, 
              assigneeId: 8, 
              due_date: (don't know how to format this), 
           },
           8: { 
              id: 8, 
              title: 'Kill Scrimgeour', 
              body: 'If we kill the minister, we can overthrow the ministery!', 
              authorId: 6, 
              assigneeId: 7, 
              due_date: (don't know how to format this), 
           },
        },
        users: {
           1: {
              id: 1, 
              username: 'Harry Potter', 
           }, 
           2: {
              id: 2, 
              username: 'Hermione Granger', 
           },
           3: {
              id: 3, 
              username: 'Ron Weasley', 
           },
           4: {
              id: 4, 
              username: 'Albus Dumbledore', 
           },
           5: {
              id: 5, 
              username: 'Severus Snape', 
           },
           6: {
              id: 6, 
              username: 'Lord Voldemort', 
           },
           7: {
              id: 7, 
              username: 'Lucius Malfoy', 
           },
           8: {
              id: 8, 
              username: 'Pius Thicknesse', 
           },
           9: {
              id: 9, 
              username: 'Neville Longbottom', 
           },
        }
      }
    }
