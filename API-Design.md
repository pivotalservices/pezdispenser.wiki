## Roles<a id="sec-1" name="sec-1"></a>

-   **User:** Any authenticated user
-   **Lessee:** The owner of a lease
-   **Infrastructure Admin:** Privileged user responsible for the provisioning,
    configuration, and operations of virtual and physical
    infrastructure in the scrapyard.
-   **System Admin:** Privileged user responsible for the maintenance and
    operations of the software layer.

## Definitions<a id="sec-2" name="sec-2"></a>

-   **kit:** physical or virtual component to be registered in pez
-   **type:** *(vague)* a piece, or group, of `kit` that can be leased
-   **item:** *(vague)* a specific instance of a type
-   **lease:** finite contract binding a `user` to an `item` of a given `type`

## Expected Role Actions<a id="sec-3" name="sec-3"></a>

### Infrastructure Admin<a id="sec-3-1" name="sec-3-1"></a>

-   Register/Unregister `kit`
-   Allocate/Deallocate `kit`
-   View unallocated `kit`
-   Create/Update/Delete `type`
-   Create/Update/Delete `item`
-   View leased/unleased `items`
-   View `items` by `type`
-   View `leases`
-   View pending `leases`

### User<a id="sec-3-2" name="sec-3-2"></a>

-   View `types`
-   View available `types`
-   View `type` details
-   Lease `type`

### Lessee<a id="sec-3-3" name="sec-3-3"></a>

-   View my `leases`
-   Renew/Extend `lease`
-   Cancel `lease`
-   (item-specific functions available only to lessee?)

### System Admin<a id="sec-3-4" name="sec-3-4"></a>

-   necessary role?

## Questions<a id="sec-4" name="sec-4"></a>

1.  Can a user have more than one lease? (Assume yes)
2.  Will pez offer any kind of operational metrics?
3.  Is there an approval process needed for a lease?
4.  How much of an `item` can be created programmatically? Or is it
    more of a function to just identifying what kit is associated with
    an `item-guid`?
5.  What is the rationale for separating the inventory and dispenser APIs as separate libraries?