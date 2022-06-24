``` 
store = {
    session: {},
    tests: {
        testsId: {
            testsData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    }
    enroll: {
        enrollId: {
            enrollData,
            subject: {subjectData of user that booked}.
            test: {testData for the booking}
        },
        optionalOrderedList: []
    }
} ```

