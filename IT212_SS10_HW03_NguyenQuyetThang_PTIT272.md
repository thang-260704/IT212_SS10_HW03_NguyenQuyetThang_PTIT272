# IT212_SS10_HW03 - Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống

// Prompt đưa vào Antigravity

```text
Act as a Senior System Analyst and Java Code Reviewer.

Context:
The Guai-api project has been indexed in Antigravity. I am reviewing the Cart module, especially the CartService.java class and the addToCart(userId, productId, quantity) method.

Current code context:

@Service
public class CartService {

    @Autowired
    private CartRepository cartRepository;

    @Autowired
    private ProductRepository productRepository;

    public void addToCart(Long userId, Long productId, int quantity) {

        Product product = productRepository.findById(productId)
            .orElseThrow(() -> new ResourceNotFoundException("Product not found"));

        CartItem item = cartRepository.findByUserIdAndProductId(userId, productId);

        if (item != null) {
            item.setQuantity(item.getQuantity() + quantity);
        } else {
            item = new CartItem(userId, productId, quantity);
        }

        cartRepository.save(item);
    }
}

Objective:
Analyze the current addToCart logic and update the SRS documentation for the Cart module.

Tasks:
1. Identify logic vulnerabilities or missing validations in the current code.
2. Focus especially on these edge cases:
   - quantity is zero or negative.
   - quantity exceeds product inventory stock.
   - existing cart item quantity + new quantity exceeds product inventory stock.
   - userId or productId is null.
   - product exists but is inactive or unavailable.
3. Convert the detected logic gaps into formal Business Rules for the SRS document.
4. The Business Rules must be clear enough for the development team to implement a patch.

Constraints:
- Do not write Java code.
- Do not invent unrelated features.
- Use SRS-style language.
- Each rule must have:
  - Rule ID
  - Rule Name
  - Description
  - Expected System Behavior
  - Error Handling
- Mention which rule fixes the current code vulnerability.

Output Format:
Return the result in Markdown with two sections:

## Logic Gap Analysis
## Business Rules for Cart Module
```

// Business Rules do AI trả về

```markdown
## Logic Gap Analysis

The current `addToCart(userId, productId, quantity)` method successfully checks whether the product exists, but it does not validate several critical business conditions before saving the cart item.

The following logic gaps are detected:

- The method does not validate whether `quantity` is greater than 0.
- The method allows negative quantity values, which may reduce the existing cart quantity incorrectly.
- The method does not check whether the requested quantity exceeds the product's available inventory.
- When the cart item already exists, the method adds the new quantity to the existing quantity but does not check whether the total quantity exceeds available stock.
- The method does not validate whether `userId` or `productId` is null.
- The method does not check whether the product is active or available for sale.
- Because of these missing checks, users may add invalid cart items or create cart quantities that cannot be fulfilled by inventory.

## Business Rules for Cart Module

### BR-CART-01: Validate User ID and Product ID

**Description:**  
The system must validate that both `userId` and `productId` are provided before processing the Add to Cart request.

**Expected System Behavior:**  
- If `userId` is null, the system must reject the request.
- If `productId` is null, the system must reject the request.
- The system must not query or save cart data when required identifiers are missing.

**Error Handling:**  
- Return validation error: `User ID is required`.
- Return validation error: `Product ID is required`.

**Fixes Current Vulnerability:**  
Yes. This prevents null identifier input from causing unexpected runtime errors or invalid cart records.

---

### BR-CART-02: Validate Product Existence

**Description:**  
The system must verify that the product exists before adding it to the cart.

**Expected System Behavior:**  
- The system must search for the product by `productId`.
- If the product does not exist, the Add to Cart operation must stop immediately.
- No cart item must be created or updated.

**Error Handling:**  
- Throw or return error: `Product not found`.

**Fixes Current Vulnerability:**  
Already partially handled in the current code using `ResourceNotFoundException`.

---

### BR-CART-03: Validate Product Availability

**Description:**  
The system must allow adding only active and available products to the cart.

**Expected System Behavior:**  
- If the product status is inactive, disabled, deleted, or unavailable for sale, the system must reject the Add to Cart request.
- The system must not create or update a cart item for unavailable products.

**Error Handling:**  
- Return error: `Product is not available for sale`.

**Fixes Current Vulnerability:**  
Yes. The current code only checks product existence but does not check product availability.

---

### BR-CART-04: Quantity Must Be Greater Than Zero

**Description:**  
The system must validate that the requested quantity is a positive integer.

**Expected System Behavior:**  
- If `quantity <= 0`, the system must reject the request.
- The system must not create a new cart item with zero or negative quantity.
- The system must not reduce an existing cart quantity through the Add to Cart function.

**Error Handling:**  
- Return validation error: `Quantity must be greater than zero`.

**Fixes Current Vulnerability:**  
Yes. This directly fixes the issue where negative quantity can reduce the cart quantity incorrectly.

---

### BR-CART-05: Requested Quantity Must Not Exceed Inventory

**Description:**  
The system must ensure that the requested quantity does not exceed the product's available stock.

**Expected System Behavior:**  
- Before creating a new cart item, compare requested `quantity` with `product.stockQuantity`.
- If requested quantity is greater than available stock, reject the request.
- The system must not save a cart item that cannot be fulfilled by inventory.

**Error Handling:**  
- Return error: `Requested quantity exceeds available stock`.

**Fixes Current Vulnerability:**  
Yes. The current code does not check inventory before saving a new cart item.

---

### BR-CART-06: Total Cart Quantity Must Not Exceed Inventory

**Description:**  
When the product already exists in the user's cart, the system must validate the total quantity after addition.

**Expected System Behavior:**  
- If a cart item already exists, calculate:
  `newTotalQuantity = existingCartQuantity + requestedQuantity`
- Compare `newTotalQuantity` with `product.stockQuantity`.
- If `newTotalQuantity` exceeds available stock, reject the request.
- The existing cart item must remain unchanged.

**Error Handling:**  
- Return error: `Total cart quantity exceeds available stock`.

**Fixes Current Vulnerability:**  
Yes. This is one of the most important missing validations in the current code.

---

### BR-CART-07: Add New Product to Cart

**Description:**  
If the product does not already exist in the user's cart and all validations pass, the system must create a new cart item.

**Expected System Behavior:**  
- Create a new `CartItem` with:
  - userId
  - productId
  - requested quantity
- Save the new cart item to the repository.

**Error Handling:**  
- If saving fails, return system error: `Unable to add product to cart`.

**Fixes Current Vulnerability:**  
No direct vulnerability, but defines the expected valid behavior.

---

### BR-CART-08: Update Existing Cart Item Quantity

**Description:**  
If the product already exists in the user's cart and all validations pass, the system must update the quantity.

**Expected System Behavior:**  
- Retrieve the existing cart item.
- Add the requested quantity to the existing quantity.
- Save the updated cart item only after inventory validation passes.

**Error Handling:**  
- If saving fails, return system error: `Unable to update cart item`.

**Fixes Current Vulnerability:**  
Yes. This ensures quantity update happens only after validation.

---

### BR-CART-09: Preserve Cart Consistency on Validation Failure

**Description:**  
If any validation fails during Add to Cart processing, the system must not modify the cart.

**Expected System Behavior:**  
- No new cart item is created.
- No existing cart item quantity is changed.
- The cart remains in its previous valid state.

**Error Handling:**  
- Return the corresponding validation or business error.

**Fixes Current Vulnerability:**  
Yes. This prevents partial or invalid cart updates.
```

// Kết luận ngắn

```text
Qua bài này, em thấy Antigravity không chỉ giúp đọc code mà còn có thể hỗ trợ chuyển lỗi logic trong code thành Business Rules trong tài liệu SRS. Đoạn code hiện tại thiếu kiểm tra quantity và tồn kho, nên có thể làm giỏ hàng bị sai lệch. Các Business Rules ở trên giúp Dev có căn cứ rõ ràng để vá lỗi và đảm bảo module Cart hoạt động đúng nghiệp vụ.
```
