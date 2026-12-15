    ARG version
    FROM almalinux:{version:-9}
    ARG course_name="Docker Training" \
        trainer_name="Ravi Reddy" \
        duration="3 days" \
        location="Redmond, WA"
    ENV coursename=$course_name \
        trainer_name=$trainer_name \
        duration=$duration \
        location=$location
    RUN echo "Course Name: $course_name, Trainer Name: $trainer_name, Duration: $duration, Location: $location, Version: $version"
    CMD ["sleep", "300"]