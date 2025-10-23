// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract SimpleStorage {
    uint256 private storedValue;

    // Сохраняет значение
    function setValue(uint256 _value) public {
        storedValue = _value;
    }

    // Возвращает сохраненное значение
    function getValue() public view returns (uint256) {
        return storedValue;
    }

    // Событие для отслеживания изменений
    event ValueChanged(uint256 newValue);
    
    function updateValue(uint256 _newValue) public {
        storedValue = _newValue;
        emit ValueChanged(_newValue);
    }
}
