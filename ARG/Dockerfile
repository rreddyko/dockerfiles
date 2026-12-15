    ARG version
    FROM almalinux:${version:-9}
    ARG version
    ARG course_name="Docker Training" \
        trainer_name="Ravi Reddy" \
        duration="3 days" \
        location="Redmond, WA"
    ENV coursename=$course_name 
    RUN echo "Course Name: $course_name, Trainer Name: $trainer_name, Duration: $duration, Location: $location, Version: $version"
    CMD ["sleep", "300"]