{
    entities: {
        users: {
            1: {
                id: 1,
                email: 'shinji@ikari.com',
                firstName: 'Shinji',
                lastName: 'Ikari',
                bio: '',
                birthday: '1/1/2000',
                gender: 'Male',
                location: 'Tokyo-3',
                profilePic: 'shinji.jpg',
                friendIds: [2],
                postIds: [1],
                commentIds: [2],
            },
            2: {
                id: 2,
                email: 'rei@ayanami.com',
                firstName: 'Rei',
                lastName: 'Ayanami',
                bio: '',
                birthday: '2/2/2000',
                gender: 'Female',
                location: 'Tokyo-3',
                profilePic: 'rei.jpg',
                friendIds: [1],
                postIds: [2],
                commentIds: [1]
            }
        },
        posts: {
            1: {
                id: 1,
                body: 'Ayyyy whats goood',
                authorId: 1,
                commentIds: [1],
                likeIds: [1]
            },
            2: {
                id: 2,
                body: 'we out???? we out...',
                authorId: 2,
                commentIds: [2],
                likeIds: [2]
            }
        },
        comments: {
            1: {
                id: 1,
                body: 'u know what it isss'
                authorId: 2,
                postId: 1
            },
            2: {
                id: 2,
                body: 'letsgoooooo!!!'
                authorId: 2,
                postId: 1
            },
        },
        likes: {
            1: {
                id: 1,
                userId: 2
            },
            2: {
                id: 2,
                userId: 1
            }      
        },
        session: {
            currentUser: 1
        },
        ui: {
            modalOpen: true
        },
        errors: {
            userErrors: [],
            sessionErrors: [],
            postErrors: []
        }
    }
}