# Error 공유 페이지 입니다. 

#### *module-domain에 @SpringBootTest 테스트 코드 작성시 autowired 문제가 발생해요..!*

<details>
<summary>[해결 방법]</summary>

<!-- summary 아래 한칸 공백 두어야함 -->



module-domain에서 @SpringBootApplication이 없어서 문제가 발생하는 문제. 

![image](https://github.com/BeomSeogKim/TIL/assets/110332047/0e694e89-6ede-4de6-a1e2-c49809d0f20c)

위 그림과 같이 상위 경로에 다음 코드를 넣어줍니다. 

```java
package com.programmers.dev;

import org.junit.jupiter.api.Test;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class ModuleApiApplicationTest {
}
```
</details>

#### *JWT 토큰을 사용한 권한 인증 테스트에서 인증이 되지 않아요...*

<details>
<summary>[해결 방법]</summary>

<!-- summary 아래 한칸 공백 두어야함 -->
1. 스프링 시큐리티 설정파일(SecurityConfiguration.class)을 편리하게 사용하기 위해 @WebMvcTest 대신 @SpringBootTest를 사용하여 컨트롤러 테스트 진행

![image](https://github.com/prgrms-be-devcourse/BE-04-CREAM/assets/70372188/04785f00-b36b-42ee-b3d3-028ee8844702)

2. .apply(SecurityMockMvcConfigurers.springSecurity()) 추가

![image](https://github.com/prgrms-be-devcourse/BE-04-CREAM/assets/70372188/ac511991-4c17-4400-a39c-d18029178c4e)

3. JwtTokenUtils, JwtConfigure 클래스를 통해 직접 액세스 토큰 생성
```java
    @Autowired
    private JwtConfigure jwtConfigure;

    ...

    private String getAccessToken(Long userId, UserRole userRole) {
        return "Bearer " + JwtTokenUtils.generateAccessToken(String.valueOf(userId), userRole.toString(), jwtConfigure.getSecretKey(), jwtConfigure.getAccessTokenExpiryTimeMs());
    }
```

4. 생성된 액세스 토큰을 AUTHORIZATION 헤더에 넣는다.
![image](https://github.com/prgrms-be-devcourse/BE-04-CREAM/assets/70372188/688e0bc0-67fb-4f11-83bf-15960f475a8e)

- 사용 예시(링크로 대체 예정)
```java
@Transactional
@ExtendWith(RestDocumentationExtension.class)
@SpringBootTest
@AutoConfigureMockMvc
class InventoryControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @Autowired
    private UserRepository userRepository;

    @Autowired
    private BrandRepository brandRepository;

    @Autowired
    private ProductRepository productRepository;

    @Autowired
    private JwtConfigure jwtConfigure;

    @BeforeEach
    void setup(WebApplicationContext webApplicationContext, RestDocumentationContextProvider restDocumentationContextProvider) {
        this.mockMvc = MockMvcBuilders.webAppContextSetup(webApplicationContext)
                .addFilter(new CharacterEncodingFilter("UTF-8", true))
                .apply(SecurityMockMvcConfigurers.springSecurity())
                .apply(documentationConfiguration(restDocumentationContextProvider)
                        .operationPreprocessors()
                        .withRequestDefaults(modifyUris().host("13.125.254.94"), prettyPrint())
                        .withResponseDefaults(modifyUris().host("13.125.254.94"), prettyPrint()))
                .build();
    }

    @Test
    @DisplayName("보관판매 신청을 하면 보관판매 ID를 반환받는다.")
    void 보관판매에_성공하면_생성된_보관판매_ID를_반환받는다() throws Exception {
        User user = createUserHavingMoney(10_000L);
        String accessToken = getAccessToken(user.getId(), user.getUserRole());
        Product product = getTargetProduct();

        InventoryStoreRequest request = crateStoreRequest(product.getId(), 3L, user.getAddress());


        mockMvc.perform(post("/api/inventories/store")
                        .header(HttpHeaders.AUTHORIZATION, accessToken)
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(request))
                )
                .andDo(print())
                .andDo(document("inventory-store",
                        requestHeaders(
                                headerWithName(CONTENT_TYPE).description("content type"),
                                headerWithName(CONTENT_LENGTH).description("content length")
                        ),
                        requestFields(
                                fieldWithPath("productId").description("id of product"),
                                fieldWithPath("quantity").description("price of bidding"),
                                fieldWithPath("returnZipcode").description("returnZipcode of inventory"),
                                fieldWithPath("returnAddress").description("returnAddress of inventory"),
                                fieldWithPath("returnAddressDetail").description("returnAddressDetail of inventory")
                        ),
                        responseFields(
                                fieldWithPath("inventoryIds").description("created inventoryIds")
                        )
                ));
    }

    private String getAccessToken(Long userId, UserRole userRole) {
        return "Bearer " + JwtTokenUtils.generateAccessToken(String.valueOf(userId), userRole.toString(), jwtConfigure.getSecretKey(), jwtConfigure.getAccessTokenExpiryTimeMs());
    }

    private User createUserHavingMoney(Long account) {
        return userRepository.save(new User("test@email.com", "test", "sellUser", account, new Address("00001", "인천", "연수구"), UserRole.ROLE_USER));
    }

    private Product getTargetProduct() {
        Brand brand = new Brand("ADIDAS");
        brandRepository.save(brand);

        ProductInfo productInfo = new ProductInfo("ADI-001", LocalDateTime.now(), "BLACK", 50_000L);
        Product product = new Product(brand, "SUPER-STAR", productInfo, 250);

        return productRepository.save(product);
    }

    private InventoryStoreRequest crateStoreRequest(Long productId, Long quantity, Address address) {
        return new InventoryStoreRequest(productId, quantity, address.getZipcode(), address.getAddress(), address.getAddressDetail());
    }
}
```
</details>