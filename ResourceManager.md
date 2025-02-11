# ReourceManager

<aside>

Project J에서는 게임 내 리소스를 효율적으로 로드하고 관리하기 위해 Addressable 기반의 
ResourceManager를 구현했다.

이 시스템은 Addressable을 활용한 동적 로딩, PoolManager와 연계하여 오브젝트 재사용을 목표로 설계되었다.

</aside>

### ResourceManager 시스템 개요

> Project R.O.A.D 프로젝트에서 Resource.Load의 경우에는 Addressable 빌드 파일이 CDN 서버에 있었기 때문에  Title씬에서 필수로 사용해야하는 리소스만 Resource.Load 를 진행했었다.
> 
- Resources.Load 방식의 문제점
    - 모든 리소스를 한 번에 로드해야하는 비효율성 존재
    - 빌드 파일 크기 증가(특히 .exe나 apk 파일의 메모리 부담 발생)
- Addressable을 활용한 리소스 로딩
    - Addressable을 활용하여 필요한 리소스만 로드 할 수 있도록 구현
    - 비동기 로딩을 통해 로딩 속도 개선
- Addressable을 이용한 리소스 로딩 코드
    
    ```csharp
    public T LoadAndGet<T>(string addressable)
    {
        if (datas.ContainsKey(addressable))
            return (T)datas[addressable].Result;
    
        var handle = Addressables.LoadAssetAsync<T>(addressable);
        handle.WaitForCompletion();
    
        if (handle.Status != AsyncOperationStatus.Succeeded)
            return default(T);
    
        datas.Add(addressable, handle);
        return handle.Result;
    }
    
    ```
    

### PoolManager와 연계한 오브젝트 재사용

- PoolManager와 연계하여 리소스 로드시 풀링이 바로 가능하도록 하였다.
- 기존 오브젝트를 재사용이 가능하도록 최적화를 진행
- PoolManager를 활용한 리소스 로딩
    
    ```csharp
    public GameObject LoadAndPop(string path, Transform parent = null, int poolCount = 1)
    {
        GameObject original = LoadAndGet<GameObject>(path);
        if (original == null)
        {
            Debug.Log($"Fail to load prefab : {path} ");
            return null;
        }
        poolManager.CreatePool(original, poolCount);
        return poolManager.Pop(original, parent).gameObject;
    }
    
    ```