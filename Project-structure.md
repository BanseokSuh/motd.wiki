# (2024.07.28 기준)

# 프로젝트 구조

```
src
├── main
│   ├── java
│   │   └── com
│   │       └── banny
│   │           └── motd
│   │               ├── MotdApplication.java
│   │               ├── domain
│   │               │   ├── alarm
│   │               │   │   ├── api
│   │               │   │   │   └── AlarmController.java
│   │               │   │   ├── application
│   │               │   │   │   ├── AlarmService.java
│   │               │   │   │   ├── AlarmServiceImpl.java
│   │               │   │   │   ├── consumer
│   │               │   │   │   │   └── AlarmConsumer.java
│   │               │   │   │   ├── producer
│   │               │   │   │   │   └── AlarmProducer.java
│   │               │   │   │   └── repository
│   │               │   │   │       ├── AlarmRepository.java
│   │               │   │   │       └── EmitterRepository.java
│   │               │   │   ├── domain
│   │               │   │   │   ├── Alarm.java
│   │               │   │   │   ├── AlarmArgs.java
│   │               │   │   │   ├── AlarmType.java
│   │               │   │   │   └── event
│   │               │   │   │       └── AlarmEvent.java
│   │               │   │   └── infrastructure
│   │               │   │       └── entity
│   │               │   │           └── AlarmEntity.java
│   │               │   ├── comment
│   │               │   │   ├── api
│   │               │   │   │   ├── CommentController.java
│   │               │   │   │   └── dto
│   │               │   │   │       └── request
│   │               │   │   ├── application
│   │               │   │   │   ├── CommentService.java
│   │               │   │   │   ├── CommentServiceImpl.java
│   │               │   │   │   └── repository
│   │               │   │   │       └── CommentRepository.java
│   │               │   │   ├── domain
│   │               │   │   │   └── Comment.java
│   │               │   │   └── infrastructure
│   │               │   │       └── entity
│   │               │   │           └── CommentEntity.java
│   │               │   ├── post
│   │               │   │   ├── api
│   │               │   │   │   ├── PostController.java
│   │               │   │   │   └── dto
│   │               │   │   │       ├── request
│   │               │   │   │       └── response
│   │               │   │   ├── application
│   │               │   │   │   ├── PostService.java
│   │               │   │   │   ├── PostServiceImpl.java
│   │               │   │   │   └── repository
│   │               │   │   │       └── PostRepository.java
│   │               │   │   ├── domain
│   │               │   │   │   └── Post.java
│   │               │   │   └── infrastructure
│   │               │   │       ├── PostRepositoryCustom.java
│   │               │   │       ├── PostRepositoryCustomImpl.java
│   │               │   │       └── entity
│   │               │   │           └── PostEntity.java
│   │               │   ├── reaction
│   │               │   │   ├── api
│   │               │   │   │   └── ReactionController.java
│   │               │   │   ├── application
│   │               │   │   │   ├── ReactionService.java
│   │               │   │   │   ├── ReactionServiceImpl.java
│   │               │   │   │   └── repository
│   │               │   │   │       └── ReactionRepository.java
│   │               │   │   ├── domain
│   │               │   │   │   ├── Reaction.java
│   │               │   │   │   └── ReactionType.java
│   │               │   │   └── infrastructure
│   │               │   │       └── entity
│   │               │   │           └── ReactionEntity.java
│   │               │   └── user
│   │               │       ├── api
│   │               │       │   ├── UserController.java
│   │               │       │   └── dto
│   │               │       │       ├── request
│   │               │       │       └── response
│   │               │       ├── application
│   │               │       │   ├── UserService.java
│   │               │       │   ├── UserServiceImpl.java
│   │               │       │   └── repository
│   │               │       │       ├── UserCacheRepository.java
│   │               │       │       ├── UserRepository.java
│   │               │       │       └── UserTokenManager.java
│   │               │       ├── domain
│   │               │       │   ├── Gender.java
│   │               │       │   ├── Tokens.java
│   │               │       │   ├── User.java
│   │               │       │   └── UserRole.java
│   │               │       └── infrastructure
│   │               │           ├── UserRepositoryCustom.java
│   │               │           ├── UserRepositoryCustomImpl.java
│   │               │           └── entity
│   │               │               └── UserEntity.java
│   │               └── global
│   │                   ├── configuration
│   │                   │   ├── AuthenticationConfiguration.java
│   │                   │   ├── RedisConfiguration.java
│   │                   │   ├── SecurityConfiguration.java
│   │                   │   ├── WebConfiguration.java
│   │                   │   └── filter
│   │                   │       └── JwtTokenFilter.java
│   │                   ├── entity
│   │                   │   └── BaseEntity.java
│   │                   ├── enums
│   │                   │   └── TargetType.java
│   │                   ├── exception
│   │                   │   ├── ApplicationException.java
│   │                   │   ├── CustomAuthenticationEntryPoint.java
│   │                   │   ├── ErrorResponseEntity.java
│   │                   │   ├── ErrorResult.java
│   │                   │   ├── GlobalControllerAdvice.java
│   │                   │   └── ResultType.java
│   │                   ├── helper
│   │                   │   └── SerializeHelper.java
│   │                   ├── response
│   │                   │   ├── Response.java
│   │                   │   └── ResultObject.java
│   │                   └── util
│   │                       ├── ClassUtils.java
│   │                       └── JwtTokenUtils.java
│   └── resources
│       └── application.yml
└── test
    └── java
        └── com
            └── banny
                └── motd
                    ├── MotdApplicationTests.java
                    └── domain
                        ├── post
                        │   ├── api
                        │   └── application
                        │       └── PostServiceTest.java
                        └── user
                            ├── api
                            ├── application
                            │   └── UserServiceTest.java
                            └── fixture
                                └── UserEntityFixture.java
```